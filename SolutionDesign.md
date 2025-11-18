# Healthcare Feedback Module — Solution Design

## 1. Objectives & Scope
- Deliver a working proof-of-concept composed of (a) patient-facing Blazor WebAssembly client, (b) ASP.NET (.NET 8) + MySQL backend, and (c) Blazor Server configuration console.
- Support the “tap the pain zones” workflow on images per pathology, storing up to three points per survey response.
- Allow clinical team to upload/manage pathology images, draw ODV zones with color-coded severities, and publish configurations consumed by the client and server logic.
- Keep integration surface simple so the customer team can plug the module into the existing solution later.

## 2. Assumptions
- Authentication/authorization is handled by the host system; for the PoC we stub a JWT bearer handler with static roles (`Patient`, `Practitioner`, `Configurator`).
- MySQL instance and connection secrets will be provided via the hosting environment; local development uses Dockerized MySQL 8 + EF Core migrations.
- Image assets are small (<5 MB) JPEG/PNG files and can be stored on disk (wwwroot/uploads) for the PoC; production can swap to S3/Azure Blob by replacing the file service.
- Surveys only target one pathology at a time, determined by the exercise being performed.

## 3. High-Level Architecture
- **Client (Blazor WASM)**  
  Loads exercise context, renders corresponding body image, captures up to three tap positions, and posts them to the API. Offline mode is out of scope; assumes always-online tablet usage.
- **Server API (ASP.NET Core minimal APIs)**  
  Handles CRUD for pathologies, images, ODV zones, receives patient tap submissions, maps taps to configured zones, and persists responses. Uses EF Core + MySQL.
- **Configuration Console (Blazor Server)**  
  Shares Backend project for data access; exposes admin UI to manage ODV types, exercises, zone drawings, and severity legend.
- **Shared library** for DTOs, validation, and mapping logic (tap-to-zone hit detection) referenced by both UI projects.

```
Blazor WASM (patient)  →  ASP.NET API (.NET 8)  ↔  MySQL
Blazor Server (config) ↗︎                        ↙︎ shared models/services
```

```mermaid
flowchart LR
    subgraph Client["Client Applications"]
        WASM["Blazor WASM<br/>Patient Tablet"]
        CONFIG["Blazor Server<br/>Configurator"]
    end
    subgraph Server["ASP.NET Core API"]
        API[(Minimal API)]
        Mapper["Zone Mapping<br/>Service"]
    end
    subgraph Data["MySQL"]
        DB[(Medical Schema)]
    end
    WASM -- REST/JSON --> API
    CONFIG -- REST/gRPC --> API
    API -- EF Core --> DB
    Mapper -. shared library .- WASM
    Mapper -. shared library .- CONFIG
```

## 4. Data Model (initial draft)
| Table | Key Fields | Notes |
| --- | --- | --- |
| `Pathologies` | `Id`, `Name`, `Description` | Represents pathology/ODV type (knee, shoulder, etc.). |
| `Exercises` | `Id`, `PathologyId`, `Name` | Links exercise to a pathology. |
| `BodyImages` | `Id`, `PathologyId`, `StoragePath`, `Width`, `Height` | Single active image per pathology for PoC. |
| `Zones` | `Id`, `BodyImageId`, `Name`, `Severity`, `ColorHex` | Metadata for each ODV zone. |
| `ZonePolygons` | `Id`, `ZoneId`, `Points (JSON)` | Stores the polygon path as normalized percentages for resolution independence. |
| `SurveySessions` | `Id`, `PatientId`, `ExerciseId`, `CreatedAt` | Captures survey context. |
| `PainPoints` | `Id`, `SurveySessionId`, `Ordinal`, `XPercent`, `YPercent`, `MatchedZoneId (nullable)` | Up to three points per session. |

```mermaid
classDiagram
    class Pathology {
        +Guid Id
        +string Name
        +string Description
    }
    class Exercise {
        +Guid Id
        +Guid PathologyId
        +string Name
    }
    class BodyImage {
        +Guid Id
        +Guid PathologyId
        +string StoragePath
        +int Width
        +int Height
    }
    class Zone {
        +Guid Id
        +Guid BodyImageId
        +string Name
        +Severity Severity
        +string ColorHex
    }
    class ZonePolygon {
        +Guid Id
        +Guid ZoneId
        +json Points
    }
    class SurveySession {
        +Guid Id
        +Guid PatientId
        +Guid ExerciseId
        +DateTime CreatedAt
    }
    class PainPoint {
        +Guid Id
        +Guid SurveySessionId
        +int Ordinal
        +decimal XPercent
        +decimal YPercent
        +Guid? MatchedZoneId
    }
    Pathology "1" --> "many" Exercise
    Pathology "1" --> "many" BodyImage
    BodyImage "1" --> "many" Zone
    Zone "1" --> "many" ZonePolygon
    SurveySession "1" --> "many" PainPoint
    PainPoint "many" --> "0..1" Zone
```

## 5. API Surface (initial)
| Method | Route | Description |
| --- | --- | --- |
| `GET /api/pathologies` | List available pathologies + exercises for client dropdowns. |
| `GET /api/images/{pathologyId}` | Returns active image metadata + presigned download URL. |
| `GET /api/images/{pathologyId}/zones` | Returns zone polygons + legend (used by config UI preview and server logic). |
| `POST /api/surveys/{pathologyId}/points` | Accepts up to three tap coordinates, stores session, returns mapped zone info. |
| `POST /api/images/{pathologyId}` | (Config) Upload or select base image. |
| `POST /api/images/{pathologyId}/zones` | (Config) Create/update zones along with polygon JSON. |
| `DELETE /api/zones/{zoneId}` | Remove a zone; cascade deletes polygon. |
| `POST /api/questionnaire-response` | Placeholder for future questionnaire, aligns with provided endpoint list. |

All writes require `Configurator` or `Practitioner` role; patient submissions require `Patient`.

## 6. Key Workflows
- **Patient session**  
  1. WASM client requests exercises for patient’s assigned pathology.  
  2. Loads image + zone overlay (zones only used locally for validation hints).  
  3. Captures up to three taps, normalizes to percentages (`x / imageWidth`).  
  4. Calls `POST /api/surveys/{pathologyId}/points`.  
  5. Server persists session, runs point-in-polygon matching (shared utility) to tag severity, returns summary to show confirmation modal.

```mermaid
sequenceDiagram
    participant Patient as Patient Tablet
    participant API as ASP.NET API
    participant DB as MySQL
    Patient->>API: GET /api/pathologies
    API-->>Patient: Exercises + Pathologies
    Patient->>API: GET /api/images/{id}
    API-->>Patient: Image metadata + URL
    Patient->>Patient: User taps up to 3 points
    Patient->>API: POST /api/surveys/{id}/points
    API->>DB: Persist session + points
    API->>API: Run zone matching service
    API-->>Patient: Matched zones + confirmation summary
```

- **Configurator zone editing**  
  1. Admin opens Blazor Server console, chooses pathology/exercise.  
  2. Uploads or selects reference image.  
  3. Uses canvas-based drawing tool (SkiaSharp or HTML `<canvas>` interop) to paint polygons with brush sizes and eraser.  
  4. UI converts drawing to simplified polygon arrays (Douglas–Peucker).  
  5. Saves via API; server stores polygons as JSON and regenerates derived overlays.

```mermaid
flowchart LR
    Admin[Configurator]
    UI[Blazor Server UI]
    Canvas[Canvas Tool<br/>Draw/Eraser]
    API[(ASP.NET API)]
    DB[(MySQL)]
    Admin --> UI --> Canvas
    Canvas --> UI
    UI -->|Save image/zone| API --> DB
    DB --> API -->|Refresh zones| UI
```

## 7. Technology Choices
- .NET 8 solution with three projects: `Medical.Module.Api`, `Medical.Module.Client`, `Medical.Module.Config`.
- Shared class library `Medical.Module.Shared` for DTOs, EF entities, AutoMapper profiles, validation, and shared services.
- EF Core 8 with `Pomelo.EntityFrameworkCore.MySql`.
- Minimal APIs for quick PoC; can upgrade to traditional controllers if needed.
- FluentValidation for request DTOs; ensures max 3 points, normalized coordinates.
- Frontend UI frameworks: MudBlazor for consistent components + responsive design.
- Canvas drawing: leverage `Blazor.Extensions.Canvas` or `SkiaSharp.Views.Blazor` for precise zone editing + eraser support.

## 8. Touch & Accessibility Considerations
- Large (48px) tap targets and spacing to meet tablet touch guidelines.
- Visual feedback (glowing marker) when a point is recorded; ability to delete/reorder points.
- Colorblind-friendly palette in configuration UI, plus optional hatching patterns to differentiate severities.

## 9. Validation & Mapping Logic
- Store polygons as normalized floats so any client-side image scaling remains accurate.
- Point-in-polygon implemented once inside shared service; server uses it to determine zone severity; client uses it optimistically for UI hints but final authority is server.
- Zones cannot overlap; configuration tool enforces exclusivity by checking new polygon against existing ones before saving.

## 10. Deployment & DevOps
- Single `docker-compose` stack for local dev: API + MySQL + seq (optional).  
- CI pipeline steps: restore, build, run tests, publish WASM assets, run EF migrations against test DB, package docker images.
- Deliverables packaged as a .NET solution plus SQL migration scripts and seed data (sample pathologies/zones), with instructions in README.

## 11. Security & Compliance
- All endpoints behind HTTPS; enforce CORS only for approved origins.  
- Use DTO sanitization to avoid uploading arbitrary files; limit MIME types.  
- Log audit trail for configuration changes.  
- No PHI stored within PoC; patient identifiers can be GUID placeholders provided by host system.

## 12. Testing Strategy
- Unit tests for zone matching, validation rules, and EF repositories using `Respawn` + MySQL test container.  
- Playwright tests for WASM tapping workflow (mouse + touch simulation).  
- Manual checklist for configuration canvas interactions (add/erase, brush sizes, zoom).

## 13. Delivery Plan
1. **Week 1** – Solution skeleton, shared models, EF migrations, seed data.  
2. **Week 2** – API endpoints + zone matching service with unit tests.  
3. **Week 3** – Blazor WASM client (tap UI, confirm dialog, API wiring).  
4. **Week 4** – Blazor Server configuration console (upload, draw, severity assignment).  
5. **Week 5** – Polish, documentation, deployment scripts, hand-off.

## 14. Hand-off Materials
- Source repository with instructions for running each project.  
- Database migration scripts + sample dataset.  
- Admin credentials for demo.  
- Recorded demo (optional) walking through patient flow and zone configuration.

