# Journal Personnel IA avec Multimodalité

## Module 4 — Media Library Technical Report

**Project:** MEMORA (`D:\CODING WORKSPACE\Django projects\MEMORA`)  
**Branch examined:** `module4`  
**Report date:** 2026-10-27  
**Report type:** Static implementation audit (read-only)  
**Primary module:** Module 4 — Media Library (upload, gallery, collections, favorites, timeline, local ComfyUI illustration generation)

> **Audit rule applied throughout this report:** code existence is not treated as proof that a feature works. Every statement below is labelled as **implemented**, **configured**, **test-authored**, **verified by execution**, **unverified**, **partial**, or **not implemented**, based on what could be read in the repository. Module 4 tests were **not executed** during this audit, so no Module 4 test result is claimed. Real ComfyUI execution was **not** verified here; the project's own documentation records that it was not verified on this machine either.

---

## 1. Executive Summary

Module 4 is a working-code implementation of a private, owner-scoped media library for MEMORA. It adds:

- original image upload and storage;
- gallery listing, search, type filtering, sorting, and favorites;
- user-created collections with many-to-many image membership;
- prompt-only metadata editing and confirmed deletion with storage cleanup;
- an interactive **Memory Timeline** that merges journal entries, uploaded photos, and AI illustrations in the browser;
- **local ComfyUI** illustration generation from a manual prompt, a stored summary illustration prompt, or a journal entry's title and recap.

The Module 4 AI integration is **local ComfyUI only**. There is no Gemini, Groq, hosted image API, API key, or paid fallback in `apps/media_library`. Gemini belongs to Module 3 (summaries); Module 4 can read a `Summary.illustration_prompt` that Module 3 previously stored, but Module 4 never calls Gemini itself.

The strongest parts of the implementation are:

1. **Owner scoping at every API entry point.** Media, collections, favorites, membership operations, journal references, and summary references are filtered by the authenticated user. Foreign object IDs become `404` or generic validation errors.
2. **Server-owned metadata.** The client cannot set `owner`, `media_type`, `status`, provenance, or membership through upload or update payloads. Only `prompt` is writable on an existing media row.
3. **Defence-in-depth image validation.** Uploaded files are decoded with Pillow, format-allowlisted, checked for emptiness, animation, byte size, and pixel count. Generated outputs are additionally checked for content type, declared size, decoded format, animation, dimensions, metadata, and re-encoded as PNG.
4. **ComfyUI path and response hardening.** Output references are restricted to `type="output"`, filenames/subfolders are checked against traversal and control characters, redirects are not followed, downloads are streamed with a 20 MB cap, and provider traffic bypasses environment proxies.
5. **Prompt privacy.** The journal entry's body text (`JournalEntry.text`) is never sent to ComfyUI. Only a manual prompt, the stored summary illustration prompt, or the journal title plus recap (`summary_text`) can become the generation prompt.
6. **Safe operational behaviour.** Failed generations do not create rows or files; failed uploads clean up committed files; media deletion removes the row first and deletes the file only after commit and only if no other row references it; provider errors map to safe HTTP statuses; prompt text and provider response bodies are not logged.
7. **Front-end safeguards.** Generation requires explicit consent, does not run on page load, disables controls while in flight, and uses a ref-based duplicate-submission guard. AI results are labelled as AI-generated in the gallery, result panel, and detail dialog.

The material gaps are equally important:

1. **Real ComfyUI generation is not verified.** `docs/COMFYUI.md` states that ComfyUI was not running, no model was installed, no real image was generated, and no VRAM claim was validated. `COMFYUI_CHECKPOINT` defaults to an empty string, so the default configuration returns `503 Image generation is not configured.` The AI feature is therefore **implemented and unit-tested with fakes, but not operational by default and not verified end-to-end**.
2. **Media files are not access-controlled at the file level.** In `DEBUG`, Django serves `/media/` without authentication. The URL contains an unguessable UUID and the owner ID, but it is a capability URL, not an authorization boundary. Production media delivery is explicitly unresolved.
3. **The generation endpoint is synchronous and unthrottled.** A request can occupy a Django worker for up to 180 seconds while polling ComfyUI. There is no DRF throttle, queue, concurrency cap, idempotency ledger, or cancellation of the ComfyUI job on timeout.
4. **Original uploads preserve EXIF/GPS/ICC metadata.** Uploaded bytes are stored unchanged by design. Generated images are re-encoded and stripped, but user photos are not.
5. **No pagination or server-side filtering** exists for `GET /api/media/` or collections. The timeline loads every journal page and filters in the browser.
6. **No upload quota/rate limit** exists; an authenticated user can store unlimited 10 MB files, subject only to disk capacity.

**Overall assessment:** Module 4 is a coherent, privacy-minded local-first implementation with strong authorization and image-validation habits. It is suitable for a trusted local/demo environment once ComfyUI is actually configured and verified. It is **not production-ready** because of unauthenticated media delivery, synchronous unthrottled generation, missing upload quotas/pagination, unverified real AI execution, and unresolved storage/deployment design.

---

## 2. Purpose, Scope, and Implementation Status

### 2.1 Product purpose

MEMORA is a personal AI journal. The wider system combines:

| Module | Responsibility | Relationship to Module 4 |
| --- | --- | --- |
| Module 1 | Text journal entries (`JournalEntry`) | Supplies the title/recap used to build illustration prompts; supplies timeline memories; owns the `photos` M2M link to media |
| Module 2 | Audio recording and transcription | No direct dependency in Module 4 code |
| Module 3 | AI summaries (`Summary`) via Gemini, including `illustration_prompt` | Supplies an optional stored illustration prompt and summary provenance for generated media |
| Module 4 | Media library and local ComfyUI image generation | This report |
| Module 5 (People) | Face grouping / identification | The API contract proposes `identify-faces`, but no Module 4 endpoint for it is implemented |

Module 4's page is mounted at `/app/media` and is protected by the SPA's `RequireAuth` route guard (`frontend/src/app/router.tsx:73`).

### 2.2 In-scope capabilities

- Upload JPEG, PNG, or WebP images.
- List the signed-in user's media.
- Retrieve one owned media item.
- Edit only the prompt.
- Delete an owned media item and clean up its file.
- Mark/unmark a media item as a favorite.
- Create, rename, delete, and inspect collections.
- Add/remove owned media to/from owned collections.
- Filter/search/sort the gallery.
- Display a merged timeline of journal entries and media.
- Generate an illustration with a local ComfyUI instance from:
  - a manual prompt;
  - a selected summary's stored `illustration_prompt`;
  - a selected journal entry's title + `summary_text` recap.
- Preserve provenance: journal link through `JournalEntry.photos`, summary foreign key, provider/model fields.

### 2.3 Explicitly out of scope / not implemented

- Hosted image generation (no Gemini/Groq/OpenAI/Replicate/fal call in Module 4).
- Background job queue or asynchronous image generation.
- Image-to-image, inpainting, masks, LoRAs, multiple images per request, or multiple workflow templates.
- Face recognition or `identify-faces` endpoint.
- Linking an **uploaded** photo to a journal entry or summary through a Module 4 API endpoint.
- Server-side media pagination or full-text media search.
- Upload quota accounting or per-user disk limits.
- EXIF/GPS stripping for original uploads.
- Production media delivery/authorization.
- Automatic model download, licensing checks, or GPU capability detection.

### 2.4 Status matrix

Legend:

- **Implemented** — code path exists and is internally coherent.
- **Test-authored** — repository tests exist for the behaviour, but were not run in this audit.
- **Verified here** — actually executed or observed during this audit. *No Module 4 runtime behaviour was verified here.*
- **Unverified** — cannot be confirmed without running the system or external services.
- **Not implemented** — no code path found.

| Capability | Status | Evidence / caveat |
| --- | --- | --- |
| Media models and migrations | Implemented | `apps/media_library/models.py`; migrations `0001`–`0004` |
| Upload with decoded-image validation | Implemented; test-authored | `serializers.py:128-190`; tests in `MediaUploadApiTests` |
| Owner-scoped list/detail/update/delete | Implemented; test-authored | `views.py:54-105`; `MediaFileDetailApiTests` |
| Prompt-only PATCH/PUT | Implemented; test-authored | `serializers.py:193-220`; detail tests |
| Favorites | Implemented; test-authored | `views.py:207-221`; `FavoriteApiTests` |
| Collections and membership | Implemented; test-authored | `views.py:224-317`; collection tests |
| Gallery UI | Implemented; test-authored | `MediaLibraryPage.tsx`; 45 page tests authored |
| Memory Timeline | Implemented; test-authored | `MemoryTimeline.tsx`, `timelineHelpers.ts`; helper + page tests |
| ComfyUI workflow template | Implemented | `workflows/stable_diffusion_1_5_text_to_image.json` |
| ComfyUI client | Implemented; test-authored with fakes | `comfyui.py`; `ComfyUIClientTests` |
| Real ComfyUI generation | **Unverified** | `docs/COMFYUI.md` records no running ComfyUI, no checkpoint, no real image |
| Default generation configuration | **Not operational** | `COMFYUI_CHECKPOINT` defaults to empty → configuration error → `503` |
| Server-side generation throttling | **Not implemented** | No DRF throttle class or concurrency guard in settings/views |
| Background queue / cancellation | **Not implemented** | Synchronous polling; docs state timeout does not cancel the ComfyUI job |
| Idempotency | **Not implemented** | Documented limitation; repeated POST creates another image |
| Failed-generation persistence | **Not implemented** | No `failed` rows are written; status enum exists but is unused for failures |
| Media pagination | **Not implemented** | REST framework has no pagination config; media queryset is returned in full |
| Server-side media search/filter | **Not implemented** | Filtering/searching is client-side |
| Upload EXIF/GPS stripping | **Not implemented** | Upload bytes stored unchanged; documented caveat |
| Upload-to-journal linking API | **Not implemented** | Only generation links via `journal_entry.photos.add(media)` |
| Production media authorization | **Unresolved / not implemented** | `/media/` is served unauthenticated only in `DEBUG`; production delivery is an open decision |
| Face identification | **Not implemented** | API contract §3.6 is marked `[PROPOSED]` |
| Real browser end-to-end test | **Unverified** | No E2E run during this audit |
| Module 4 test execution | **Not run here** | 155 backend + 75 frontend test cases exist in source; results unknown |

### 2.5 Evidence boundaries

This report is based on:

- reading the backend app, settings, root URLs, migrations, and documentation;
- reading the frontend feature, services, types, routes, and tests;
- reading the repository's own verification notes (`docs/COMFYUI.md`, `docs/API_CONTRACT.md`);
- counting test methods and inspecting test names, not running them.

It does **not** establish:

- that ComfyUI is installed, reachable, or able to produce an image on the target GPU;
- that the Module 4 test suite passes;
- that the UI behaves correctly in a real browser against a live backend;
- that the project has been deployed or is production-ready;
- that no runtime bug exists outside the inspected paths.

---

## 3. Architecture and Request Flows

### 3.1 Component map

```text
┌─────────────────────────────────────────────────────────────────────┐
│ Browser (React 18 + Vite 5, dev server on port 3000)                │
│                                                                     │
│  /app/media  → MediaLibraryPage                                     │
│       ├─ mediaApi / apiClient  (session cookie + X-CSRFToken)       │
│       ├─ journalApi.listAll()  (Module 1 data)                      │
│       ├─ summariesApi.list()   (Module 3 data)                      │
│       └─ <img src="/media/..."> for stored files                    │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ Vite proxy: /api, /media, /accounts, /people
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ Django 5.2 + DRF (default port 8000)                                │
│                                                                     │
│  SessionAuthentication + IsAuthenticated                            │
│  /api/media/… → media_library views/serializers                     │
│  /media/…     → Django static serve only when DEBUG=True            │
│                                                                     │
│  SQLite (db.sqlite3)          Local filesystem (media/)             │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ HTTP (server-side only)
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ Local ComfyUI, default http://127.0.0.1:8188                        │
│  POST /prompt → GET /history/{prompt_id} → GET /view                │
│  API-format SD 1.5 workflow → PNG output                            │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.2 Backend components

| Component | Responsibility |
| --- | --- |
| `apps/media_library/models.py` | `MediaFile`, `MediaCollection`, upload path, indexes, ordering |
| `apps/media_library/serializers.py` | Upload validation, safe file URL, detail/update fields, generation request resolution, collection validation |
| `apps/media_library/views.py` | Owner-scoped list/detail/delete, generation orchestration, favorites, collection CRUD and membership |
| `apps/media_library/comfyui.py` | The only ComfyUI HTTP client; workflow substitution, polling, download, sanitization |
| `apps/media_library/journal_context.py` | Owner-scoped journal lookup and private prompt building |
| `apps/media_library/urls.py` | Routes mounted under `/api/media/` |
| `apps/media_library/migrations/0001–0004` | Schema history |
| `config/settings.py` | Media limits, ComfyUI config, session/CSRF/CORS, DRF defaults |
| `config/urls.py` | Mounts `/api/media/`; serves `/media/` unauthenticated in `DEBUG` |

### 3.3 Frontend components

| Component | Responsibility |
| --- | --- |
| `frontend/src/features/media-library/pages/MediaLibraryPage.tsx` | Page orchestration: media/collections/journal/summaries loading, gallery/timeline switch, CRUD state, notices |
| `frontend/src/features/media-library/components/UploadForm.tsx` | Local preview, client-side validation, multipart upload |
| `frontend/src/features/media-library/components/GenerateImageForm.tsx` | Source selection, prompt review, size/steps/seed, consent, generation, result |
| `frontend/src/features/media-library/components/MediaDetailDialog.tsx` | Detail view, prompt edit, favorite, collections, delete |
| `frontend/src/features/media-library/components/MemoryTimeline.tsx` | Timeline UI, filters, grouping, paging, journal dialog |
| `frontend/src/features/media-library/timelineHelpers.ts` | Pure merge/filter/group logic for timeline |
| `frontend/src/features/media-library/artHelpers.ts` | Prompt precedence mirror and generation-error classification |
| `frontend/src/services/media.ts` | Typed API wrapper for all Module 4 endpoints |
| `frontend/src/services/apiClient.ts` | Fetch wrapper: credentials, CSRF bootstrap/header, JSON parsing, `ApiError` |
| `frontend/src/services/journal.ts`, `summaries.ts` | Existing Module 1/3 read APIs reused by the media page |

### 3.4 Request flows

#### List and page load

1. `MediaLibraryPage` loads four resources independently:
   - `GET /api/media/`
   - `GET /api/media/collections/`
   - `GET /api/journal/entries/?page=1&page_size=100` and subsequent pages until exhausted (`journalApi.listAll`)
   - `GET /api/summaries/`
2. Each resource has its own loading/error state. A failure in one does not blank the others; the timeline shows partial-data warnings.
3. No media request is paginated. The page receives the entire owned media list and performs search/type/sort/favorites/collection filtering in memory.

#### Upload

1. The browser validates file type/size for immediate feedback and shows a local object-URL preview.
2. `POST /api/media/` with `multipart/form-data` and field `file`.
3. The server ignores any client-supplied owner/type/status/provenance, decodes and validates the image, stores it under `users/{owner_id}/{YYYY}/{MM}/{uuid}.ext`, and returns `201`.
4. The page prepends the returned item, clears collection/favorites filters, and shows success.

#### Generation

1. The browser sends JSON to `POST /api/media/generate/` with CSRF header and session cookie.
2. The serializer resolves all IDs against the authenticated owner, determines the prompt by precedence, and validates size/steps/seed.
3. The view logs only non-sensitive metadata, calls `ComfyUIClient.generate`, and waits synchronously.
4. ComfyUI submits, polls, and returns an image; the client validates and sanitizes it.
5. The view stores a PNG as an `ai_generated` `MediaFile`, optionally links the journal entry through `photos.add`, and returns `201`.
6. The page shows the result with AI disclosure, provenance links, favorite action, detail action, and an "Open source memory" timeline action.

#### Read, update, delete

- `GET /api/media/{id}/`: owner-scoped; another user's ID returns `404`.
- `PATCH`/`PUT`: only `prompt` is writable; other fields are read-only/ignored.
- `DELETE`: row deleted inside a transaction; file deletion scheduled `on_commit` and skipped if another row references the file.
- Collection deletion removes only grouping/join rows; media rows and files stay.

#### Timeline

- The timeline makes **no additional network request**. It is derived from the media, journal, and summary arrays already loaded by the page.
- Journal events use `JournalEntry.created_at`; media events use `MediaFile.created_at`.
- Links between events come from `entry.photos` (media IDs) and `media.journal_entries` / `media.summary_id`.

---

## 4. Data Model and Persistence

### 4.1 `MediaFile`

Defined in `apps/media_library/models.py:15-70`.

| Field | Type / behaviour |
| --- | --- |
| `id` | `BigAutoField` |
| `owner` | FK to `AUTH_USER_MODEL`, `CASCADE`, `related_name="media_files"` |
| `file` | `ImageField(upload_to=media_upload_path)` |
| `media_type` | CharField(12), choices `original` / `ai_generated`, default `original` |
| `prompt` | TextField, blank by default |
| `status` | CharField(12), choices `pending` / `processing` / `succeeded` / `failed`, default `succeeded` |
| `is_favorite` | Boolean, default `False`, DB-indexed |
| `summary` | FK to `summaries.Summary`, nullable, blank, DB-indexed, `SET_NULL`, `related_name="media_files"` |
| `provider` | CharField(32), blank/default `""` |
| `model` | CharField(255), blank/default `""` |
| `created_at` | `auto_now_add` |
| `updated_at` | `auto_now` |

Model metadata:

- Ordering: `("-created_at", "-id")`.
- Composite index: `(owner, -created_at)` named `media_owner_created_idx`.
- There is **no** direct `journal_entry` foreign key. Journal provenance is owned by `JournalEntry.photos`, a many-to-many field on the journal side (`apps/journal/models.py:20-25`).
- `status` is present but is not used to represent in-progress or failed generations in the current code. All uploads and successful generations are written as `succeeded`; failures create no row.

#### Storage path

```python
def media_upload_path(instance, filename):
    suffix = Path(filename).suffix.lower()
    return f"users/{instance.owner_id}/{timezone.now():%Y-%m}/{uuid.uuid4().hex}{suffix}"
```

Properties:

- Per-user directory, year/month partition, UUID filename.
- The extension comes from the server-normalized name for uploads (`upload.jpg`, `upload.png`, `upload.webp`) or from `generated.png` for AI output.
- The URL is unguessable in practice, but **not an access-control boundary**.
- `MEDIA_URL = "media/"` has no leading slash; the serializer normalizes it and builds an absolute URL from the request.

### 4.2 `MediaCollection`

Defined in `apps/media_library/models.py:73-111`.

| Field | Type / behaviour |
| --- | --- |
| `id` | `BigAutoField` |
| `owner` | FK to user, `CASCADE`, `related_name="media_collections"` |
| `name` | CharField(80) |
| `description` | TextField(500), blank, default `""` |
| `items` | M2M to `MediaFile`, blank, `related_name="collections"` |
| `created_at` | `auto_now_add` |
| `updated_at` | `auto_now` |

Model metadata:

- Ordering: `("-updated_at", "-id")`.
- DB uniqueness: `UniqueConstraint(owner, name)` named `media_collection_owner_name_uniq`.
- Index: `(owner, -updated_at)`.
- The database constraint is case-sensitive; the serializer separately rejects case-insensitive duplicates (`name__iexact`). Under concurrent requests, the serializer check is not atomic, so case-variant duplicates are theoretically possible if the DB's collation is case-sensitive. This is a low-severity data-integrity observation, not a demonstrated exploit.

### 4.3 Cross-module relations

| Relation | Location | Behaviour |
| --- | --- | --- |
| `JournalEntry.photos` → `MediaFile` | `apps/journal/models.py:20-25` | Many-to-many, `related_name="journal_entries"`, blank. Deleting a journal entry removes join rows but keeps media. |
| `Summary.journal_entry` | `apps/summaries/models.py:71-79` | Nullable FK, `SET_NULL`; deleting a summary keeps media because `MediaFile.summary` is also `SET_NULL`. |
| `Summary.illustration_prompt` | `apps/summaries/models.py:83` | Stored text used verbatim by Module 4 when a summary is selected. It is produced by Module 3's flow, not by Module 4. |
| `JournalEntry.summary_text` | `apps/journal/models.py:17` | Recap used to build a journal-based generation prompt. |
| `JournalEntry.text` | `apps/journal/models.py:15` | Journal body. **Never** sent to ComfyUI by Module 4. |

### 4.4 Migration history

| Migration | Change | Notes |
| --- | --- | --- |
| `0001_initial.py` | Creates `MediaFile` with `journal_entry_id` PositiveBigInteger | The integer was not a real FK. |
| `0002_mediafile_status.py` | Adds `status` | Enables future asynchronous states. |
| `0003_mediafile_summary_provider_model.py` | Adds `model`, `provider`, `summary`; removes `journal_entry_id` | Explicitly documents that old integer IDs came from a removed fixture/unvalidated client input and are **not backfilled**. |
| `0004_mediafile_is_favorite_mediacollection.py` | Adds `is_favorite` and `MediaCollection` | Favorite index; collection uniqueness/index. |

The `0003` migration is notable for correctness: it refuses to convert untrusted legacy IDs into real journal relationships, preserving media while dropping an unverifiable association.

### 4.5 Deletion semantics

- **User deletion:** `owner` is `CASCADE`; media rows go with the user.
- **Journal entry deletion:** M2M join rows go; media and files stay.
- **Summary deletion:** `MediaFile.summary` becomes `NULL`; media and file stay.
- **Collection deletion:** join rows go; media and files stay.
- **Media deletion:** row is deleted first; file is deleted after commit only if no other `MediaFile` row uses the same stored name. A storage failure is logged and does **not** restore the row or fail the request.
- **Orphan risk:** if storage deletion fails after the row is committed, the file remains on disk with no database row. This is a low-severity housekeeping issue, explicitly handled as best-effort.

### 4.6 Admin

- `MediaFile` is registered in Django admin with list display, filters, search over `prompt` and `owner__username`, and raw ID fields (`apps/media_library/admin.py`).
- `MediaCollection` is **not** registered.
- Operational note: staff with admin access can search prompt text. That is expected for an admin, but it reinforces that prompts are personal data and should be covered by staff-access policy.

---

## 5. HTTP API Surface and Contracts

Base path: `/api/media/` (`apps/media_library/urls.py:20-44`, mounted by `config/urls.py:116`).

### 5.1 Endpoint table

| Method | Path | Auth | Parser | Ownership / behaviour | Success |
| --- | --- | --- | --- | --- | --- |
| `GET` | `/api/media/` | Session + `IsAuthenticated` | — | Only `owner=request.user`; prefetches journal entries and collections. No pagination. | `200` array |
| `POST` | `/api/media/` | Session + `IsAuthenticated` | `MultiPartParser`, `FormParser` | Upload; server forces owner, `media_type=original`, `status=succeeded`. Client provenance ignored. | `201` |
| `GET` | `/api/media/{id}/` | Session + `IsAuthenticated` | — | `404` if not owned. | `200` |
| `PATCH` | `/api/media/{id}/` | Session + `IsAuthenticated` | `JSONParser` | Only `prompt` writable; protected fields ignored. | `200` |
| `PUT` | `/api/media/{id}/` | Session + `IsAuthenticated` | `JSONParser` | `prompt` required (may be blank). | `200` |
| `DELETE` | `/api/media/{id}/` | Session + `IsAuthenticated` | `JSONParser` | Deletes row; file cleanup after commit if unreferenced. | `204` |
| `POST` | `/api/media/generate/` | Session + `IsAuthenticated` | `JSONParser` | Owner-scoped ID resolution; local ComfyUI; stores successful result. | `201` |
| `PATCH` | `/api/media/{id}/favorite/` | Session + `IsAuthenticated` | `JSONParser` | Boolean `is_favorite`; `404` if not owned. | `200` |
| `GET` | `/api/media/collections/` | Session + `IsAuthenticated` | — | Only owned collections; item count; no pagination. | `200` array |
| `POST` | `/api/media/collections/` | Session + `IsAuthenticated` | `JSONParser` | Creates owned collection; case-insensitive duplicate check. | `201` |
| `GET` | `/api/media/collections/{id}/` | Session + `IsAuthenticated` | — | Owned collection plus serialized items. | `200` |
| `PATCH` | `/api/media/collections/{id}/` | Session + `IsAuthenticated` | `JSONParser` | Rename/description; unique name per owner. | `200` |
| `DELETE` | `/api/media/collections/{id}/` | Session + `IsAuthenticated` | `JSONParser` | Deletes grouping only; media/files stay. | `204` |
| `POST` | `/api/media/collections/{id}/items/` | Session + `IsAuthenticated` | `JSONParser` | Adds owned media to owned collection; idempotent. | `201` new / `200` already present |
| `DELETE` | `/api/media/collections/{id}/items/{media_id}/` | Session + `IsAuthenticated` | `JSONParser` | Removes owned media from owned collection; idempotent. | `204` |

### 5.2 Media representation

Fields returned by `MediaFileSerializer`:

```json
{
  "id": 11,
  "file": "http://host/media/users/1/2026/10/<uuid>.png",
  "media_type": "original",
  "prompt": "",
  "status": "succeeded",
  "is_favorite": false,
  "journal_entry_id": null,
  "journal_entries": [],
  "summary_id": null,
  "collection_ids": [],
  "provider": "",
  "model": "",
  "created_at": "2026-10-24T20:15:00.000000Z",
  "updated_at": "2026-10-24T20:15:00.000000Z"
}
```

Notes:

- `journal_entries` is a read-only list of `{id, title}` from the real M2M.
- `journal_entry_id` is a convenience field returning the **first** linked entry's PK, or `null`. The underlying relation can hold more than one entry; the summary field exposes only the first.
- `collection_ids` is computed from the prefetched collections.
- `file` is produced by `SafeMediaImageField`: it never exposes a filesystem path, normalizes a missing leading slash, and builds an absolute URL when a request is available.
- `prompt` is read-only on the upload serializer and writable only on the detail serializer.

### 5.3 Read-only / server-owned fields

`MediaFileSerializer.Meta.read_only_fields` includes `id`, `media_type`, `prompt`, `status`, `is_favorite`, `journal_entry_id`, `journal_entries`, `summary_id`, `collection_ids`, `provider`, `model`, `created_at`, `updated_at`.

The detail serializer replaces `file` with a read-only field and declares `prompt` explicitly writable. The explicitly declared read-only fields in the parent (`is_favorite`, `summary_id`, `provider`, `model`, `journal_entries`, `collection_ids`) remain read-only in the subclass.

### 5.4 Collection representation

```json
{
  "id": 7,
  "name": "Weekend trips",
  "description": "Two days by the lake.",
  "item_count": 1,
  "created_at": "2026-10-22T09:00:00Z",
  "updated_at": "2026-10-22T09:00:00Z"
}
```

`GET /api/media/collections/{id}/` adds an `items` array of media objects. `item_count` is `len(obj.items.all())`; the list view prefetches `items` so the count does not issue N+1 queries for that relation.

### 5.5 Validation and error shape

- DRF validation errors are returned in DRF's standard field-keyed envelope, e.g. `{"prompt": ["..."]}` or `{"detail": "..."}`.
- The front end normalizes these with `normalizeApiError` (`frontend/src/services/errors.ts`) and displays field or form errors.
- Unauthenticated unsafe requests under `SessionAuthentication` are rejected by the permission layer; the project's documentation uses `403` for unauthenticated generation and API calls, consistent with DRF's session-authentication behaviour.
- Cross-user object IDs are deliberately reported as `404` (or a generic “not found” validation error) to avoid confirming existence.

### 5.6 API-level observations

1. **No pagination.** `GET /api/media/` and `GET /api/media/collections/` return full result sets. `REST_FRAMEWORK` in settings defines authentication and permission defaults only.
2. **No server-side search/filter.** All gallery and timeline filtering is client-side.
3. **No upload quota/rate limit.** The only caps are per-file byte/pixel limits.
4. **No idempotency key.** Repeating a successful generation POST creates another image. Repeating a collection-item POST is idempotent (`200` if already present).
5. **No method for linking an uploaded file to a journal entry or summary.** Only generation establishes provenance automatically.
6. **Static route shadowing is covered by tests.** `MediaRouteTests` assert that `generate/`, `collections/...`, and `favorite/` routes are not captured by the integer detail route (`apps/media_library/tests.py:2194-2235`). These tests were authored, not run here.

---

## 6. Upload Pipeline

### 6.1 Client side

`UploadForm.tsx`:

- File input accepts `image/jpeg,image/png,image/webp` plus matching extensions.
- `validateUploadFile` checks:
  - non-empty file;
  - MIME type in the allowlist, or extension fallback when `file.type` is empty;
  - size ≤ 10 MB.
- Shows a local object-URL preview before upload; the URL is revoked on change/unmount.
- Calls `mediaApi.upload(file)`, which constructs `FormData` with a single `file` field.
- On success, displays "Upload complete" and lets the user open the new item.
- On failure, maps DRF `file` field errors and form errors to an accessible alert.
- Disables the submit control while uploading.

These client checks are usability checks only; the server remains authoritative.

### 6.2 Server side

`MediaFileListCreateView` (`views.py:54-73`) uses `MultiPartParser`/`FormParser` and forces:

```python
serializer.save(
    owner=self.request.user,
    media_type=MediaFile.MediaType.ORIGINAL,
    status=MediaFile.Status.SUCCEEDED,
)
```

`MediaFileSerializer.validate_file` (`serializers.py:128-168`) performs:

1. Reject empty file (`value.size == 0`).
2. Reject files larger than `MEDIA_IMAGE_MAX_BYTES` (default 10 MB).
3. Rewind and open with Pillow.
4. Capture `image.format`, `image.size`, `image.is_animated`.
5. Call `image.verify()`.
6. Catch `UnidentifiedImageError`, `Image.DecompressionBombError`, `OSError`, `SyntaxError`, `ValueError` → "Upload a valid image file."
7. Allow only decoded formats `JPEG`, `PNG`, `WEBP`; map to `.jpg`, `.png`, `.webp`.
8. Reject animated images.
9. Reject `width * height > MEDIA_IMAGE_MAX_PIXELS` (default 40,000,000).
10. Replace the client filename with `upload{extension}` to ignore client paths and force an extension matching the decoded format.
11. Rewind and return the file for storage.

Important properties:

- **Decoded content is authoritative**, not the filename or declared MIME type.
- **Original bytes are stored unchanged.** No re-encoding or metadata stripping occurs.
- The extension is normalized, but the bytes still contain their original metadata (EXIF, GPS, ICC, DPI).
- The upload is **not** linked to a journal entry or summary; any client-supplied `journal_entry_id`/`summary_id` is ignored because those fields are read-only on the upload serializer.
- The upload is always `media_type=original`, `status=succeeded`.

### 6.3 Transaction and cleanup

`MediaFileSerializer.create` (`serializers.py:170-190`) wraps the model save in `transaction.atomic()`. On failure:

- It reads `instance.file`.
- It deletes the stored file only if the `FieldFile` is marked `_committed`, meaning storage actually wrote it.
- It logs a warning if cleanup itself fails.
- It re-raises the original exception so the API returns an error rather than a false success.

This prevents a failed database write from leaving a committed file behind in the normal failure path.

### 6.4 Upload limitations

| Limitation | Consequence |
| --- | --- |
| EXIF/GPS/ICC preserved | Location and device metadata can leak if the file URL is shared or the file is exported. Documented in `docs/API_CONTRACT.md` §3.5. |
| No antivirus/content scanning | The only checks are decode/format/size/pixel/animation. Not a claim that images are malware-free. |
| No upload rate limit/quota | An authenticated user can fill disk with repeated 10 MB uploads. |
| No upload-to-journal linkage | Uploaded photos are not attached to journal memories through Module 4. |
| No pagination | Large libraries return every item in one response. |

### 6.5 Authored test coverage (not executed here)

`MediaUploadApiTests` includes tests for:

- authenticated upload and safe URL;
- spoofed filename/MIME not trusted;
- invalid image;
- disallowed format;
- empty file;
- oversized file;
- pixel-dimension cap;
- missing file;
- anonymous upload forbidden;
- server-owned owner/type;
- client provenance ignored;
- database failure removes the stored upload;
- list owner scoping;
- list authentication.

The tests are **authored**; no result is claimed.

---

## 7. AI Image Generation Pipeline

### 7.1 Provider identity

Module 4 uses **local ComfyUI only** (`apps/media_library/comfyui.py:1-8`). A repository-wide search of `apps/media_library` for `google`, `genai`, `groq`, `Gemini`, `GEMINI`, `GROQ`, `openai`, `replicate`, or `fal` returns no matches.

Consequences:

- No hosted API keys or credits are used by Module 4.
- React never receives the ComfyUI URL, workflow, or credentials.
- The Django backend is the only component that talks to ComfyUI.
- Gemini is used by Module 3 to create summaries/illustration prompts; Module 4 only reads `Summary.illustration_prompt` if the user selects a summary. Module 4 does not trigger summary generation.

### 7.2 Input resolution and prompt precedence

`GenerateImageSerializer.validate` (`serializers.py:345-493`) enforces this deterministic order:

1. **Explicit manual `prompt`** — trimmed; wins if non-empty.
2. **Selected summary's stored `illustration_prompt`** — trimmed; used verbatim. If the summary exists but its prompt is empty, the request is rejected; the server does not fall back to the journal when a summary was explicitly selected.
3. **Selected journal entry's title + `summary_text` recap** — built by `build_journal_prompt`.
4. If none yields text, reject with `400`.

The prompt is then re-checked against `MEDIA_GENERATION_MAX_PROMPT_LENGTH` (default 1000).

#### Journal prompt construction

`apps/media_library/journal_context.py:33-49`:

```python
title = " ".join((entry.title or "").split())
recap = " ".join((entry.summary_text or "").split())
parts = []
if title:
    parts.append(f'Illustrate this journal memory titled "{title}".')
if recap:
    parts.append(recap)
prompt = " ".join(parts)
return prompt[: settings.MEDIA_GENERATION_MAX_PROMPT_LENGTH].rstrip()
```

Critical privacy property: `entry.text` is not referenced. The journal body is never sent to ComfyUI. The query also loads only `id`, `title`, and `summary_text` (`journal_context.py:17-30`), so the body is not even loaded for this path.

#### Summary prompt

- `Summary.illustration_prompt` is a stored text field on Module 3's model.
- Module 4 uses it verbatim, with trimming only.
- Module 4 does not regenerate the summary and does not call Gemini.
- If a summary is selected without a journal entry, the server infers the linked journal entry from `summary.journal_entry` when present, and verifies it belongs to the user. A summary linked to a foreign user's entry is rejected.
- If both a summary and a journal entry are supplied, `summary.journal_entry_id` must equal the supplied entry's PK; otherwise the request is rejected.

### 7.3 ID ownership resolution

Every client-supplied identifier is resolved server-side:

- `journal_entry_id` → `JournalEntry.objects.only("id","title","summary_text").get(pk=..., user=user)`. Missing/foreign IDs become `JournalEntryNotFound`, converted to a generic `400` field error.
- `summary_id` → `Summary.objects.select_related("journal_entry").get(pk=..., owner=user)`. Missing/foreign IDs become a generic `400`.
- Collection `media_id` → owner-scoped existence check in `CollectionItemSerializer.validate_media_id`.
- Media detail/favorite/collection operations → owner-scoped `get_object_or_404`.

This is the core IDOR defence for Module 4.

### 7.4 Request bounds

| Parameter | Default | Enforcement |
| --- | --- | --- |
| Prompt length | 1000 chars | `MEDIA_GENERATION_MAX_PROMPT_LENGTH`; serializer and ComfyUI client |
| Size | `512x512` default; allowed `512x512`, `512x768`, `768x512` | `MEDIA_GENERATION_ALLOWED_SIZES`; exact tuple membership |
| Width/height pairing | Both or neither | Serializer rejects one-sided dimensions |
| Steps | Default 20; min 1; max 30 | `MEDIA_GENERATION_MIN_STEPS` / `MAX_STEPS` / `DEFAULT_STEPS` |
| Seed | Optional; 0 to `2^63 - 1` | Serializer `IntegerField(min_value=0, max_value=2**63-1)` |
| Unknown fields | Ignored | Serializer defines only known fields; provider receives only workflow substitutions |

The settings module validates the step/prompt bounds at startup and raises `ImproperlyConfigured` for invalid combinations (`config/settings.py:365-378`).

### 7.5 Workflow template

`apps/media_library/workflows/stable_diffusion_1_5_text_to_image.json` is an API-format workflow with seven nodes:

| Node | Class | Role |
| --- | --- | --- |
| 1 | `CheckpointLoaderSimple` | Loads `__CHECKPOINT__` |
| 2 | `CLIPTextEncode` | Positive prompt `__PROMPT__` |
| 3 | `CLIPTextEncode` | Fixed negative prompt: `blurry, low quality, deformed, duplicate, text, watermark` |
| 4 | `EmptyLatentImage` | `__WIDTH__` × `__HEIGHT__`, batch 1 |
| 5 | `KSampler` | `__SEED__`, `__STEPS__`, CFG 7.0, `euler`, `normal`, denoise 1.0 |
| 6 | `VAEDecode` | Decodes samples with the checkpoint VAE |
| 7 | `SaveImage` | Writes `memora` prefix output |

`ComfyUIClient._build_workflow` (`comfyui.py:279-328`):

- Reads the JSON from `COMFYUI_WORKFLOW_PATH`, resolved relative to `BASE_DIR` if not absolute.
- Requires a non-empty checkpoint.
- Replaces each placeholder exactly once using a recursive traversal.
- Rejects the workflow if any required placeholder appears zero times or more than once.
- Unknown template values are left unchanged.
- `__SEED__` is the request seed or a random 63-bit value from `secrets.randbelow(2**63)`.

The workflow's model, sampler, scheduler, CFG, and negative prompt are starting values, not validated model recommendations. `docs/COMFYUI.md` explicitly warns that the SD 1.5 baseline and larger sizes were not benchmarked on the target 4 GB GPU.

### 7.6 ComfyUI client lifecycle

`ComfyUIClient` (`comfyui.py:201-547`):

1. **Configuration**
   - Base URL must have scheme `http` or `https` and a non-empty netloc.
   - Workflow path resolved; checkpoint stripped.
   - `requests.Session` created with `trust_env = False` so local ComfyUI traffic is never routed through an HTTP proxy from environment variables.
   - Random `client_id` per client instance.
   - Injectable `sleep_func` and `clock` for deterministic tests.

2. **Submit**
   - `POST {base_url}/prompt` with `{"prompt": workflow, "client_id": client_id}`.
   - Timeout is bounded by the remaining total deadline.
   - `requests.Timeout` → timeout error.
   - Other request exceptions / HTTP ≥ 500 → unavailable.
   - Non-200 → generation error.
   - Non-mapping JSON → invalid output.
   - `node_errors` → generation error.
   - `prompt_id` must match `^[A-Za-z0-9_-]{1,128}$`; otherwise invalid output.

3. **Poll**
   - `GET {base_url}/history/{prompt_id}` until an entry exists or the deadline expires.
   - 404 → generation error.
   - HTTP ≥ 500 → unavailable.
   - Other non-200 → generation error.
   - Entry status `status_str == "error"` → generation error.
   - `completed is False` → pause and poll again.
   - Completed entry → pick the first `type == "output"` image.
   - Poll interval 0.75 s, but each pause is clamped to the remaining deadline.

4. **Output reference validation**
   - `type` must be `"output"`.
   - Filename must be a non-empty string ≤ 255 chars and must not contain control characters, `/`, `\`, `:`, `.` or `..`.
   - Subfolder must be a string ≤ 512 chars; if present, each `/`-separated part must be non-empty and pass the same unsafe-part check.
   - This blocks traversal and absolute-path attempts before the `/view` request.

5. **Download**
   - `GET {base_url}/view` with `filename`, `subfolder`, `type=output`.
   - `stream=True`, `allow_redirects=False`.
   - HTTP content type must be `image/jpeg`, `image/png`, or `image/webp`.
   - If `Content-Length` exists, it must be a positive integer ≤ 20 MB.
   - Streamed chunks are accumulated with a hard 20 MB cap; the deadline is checked during streaming.
   - Response is closed in a `finally` block.

6. **Sanitization**
   - Data must be non-empty.
   - Decoded format must be JPEG, PNG, or WEBP.
   - Animated images rejected.
   - Width/height must be positive, within `MEDIA_IMAGE_MAX_PIXELS`, and **exactly equal to the requested size**.
   - `image.load()` forces full decode.
   - Mode converted to RGB if not RGB/RGBA/L.
   - `image.info.clear()` removes source metadata (ComfyUI prompt/workflow text chunks, EXIF, ICC, DPI).
   - Re-encoded as PNG.
   - Final sanitized bytes must be non-empty and ≤ 20 MB.
   - Declared content type must match the actual decoded format.
   - Returns `GeneratedImage(data, "image/png")`.

This is a strong server-side output validation path. The exact completeness of metadata removal depends on Pillow's save behaviour, but the code explicitly clears `image.info` and re-encodes rather than trusting provider output.

### 7.7 Persistence

`GenerateImageView.post` (`views.py:108-204`):

1. Validate request.
2. Log only: user ID, width, height, steps, prompt character count, journal ID, summary ID.
3. Call `build_client().generate(...)`.
4. Map exceptions:
   - `ComfyUIConfigurationError` → `503 {"detail": "Image generation is not configured."}`
   - `ComfyUIUnavailableError` → `503 {"detail": "The local image generation service is unavailable."}`
   - `ComfyUITimeoutError` → `504 {"detail": "Image generation timed out. Try again."}`
   - `ComfyUIGenerationError` / `ComfyUIInvalidOutputError` → `502 {"detail": "Image generation failed."}`
5. Create `MediaFile`:
   - `owner=request.user`
   - `media_type=ai_generated`
   - `prompt=resolved_prompt`
   - `summary=selected summary or None`
   - `provider="comfyui"`
   - `model=checkpoint[:255]` or fallback `"stable-diffusion-1.5"`
   - `status=succeeded`
6. Save the PNG as `generated.png` with `ContentFile`.
7. Inside `transaction.atomic()`: save the row and, if a journal entry was resolved, `journal_entry.photos.add(media)`.
8. On any save/link exception:
   - If the file was committed, delete it.
   - Log a warning if that cleanup fails.
   - Return `500 {"detail": "The generated image could not be saved."}`
9. Return `201` with the normal media representation.

### 7.8 Metadata and provenance

A successful generated image stores:

- the **resolved prompt** (manual, summary, or journal-built);
- `provider="comfyui"`;
- the configured checkpoint name as `model` (truncated to 255 chars);
- the summary FK if a summary was selected;
- the journal link if an entry was resolved (including an entry inferred from a selected summary);
- `media_type=ai_generated`;
- `status=succeeded`.

It does **not** store:

- the negative prompt;
- width/height/steps/seed as columns;
- a generation job ID;
- a failure reason;
- a model hash.

Those values are sent to ComfyUI but not persisted in `MediaFile`. The stored prompt may also differ slightly from the exact provider prompt because `ComfyUIClient.generate` collapses all whitespace before submission (`comfyui.py:255`), while the view stores `data["resolved_prompt"]` before that collapse. This is a minor provenance inconsistency, not a functional failure.

### 7.9 Failure semantics

| Condition | HTTP | Row/file created? |
| --- | --- | --- |
| Missing/foreign journal or summary ID | `400` | No |
| No prompt and no context | `400` | No |
| Prompt too long / invalid size / invalid steps or seed | `400` | No |
| Not authenticated | `403` (session authentication) | No |
| Checkpoint/workflow not configured | `503` | No |
| ComfyUI unreachable | `503` | No |
| Deadline exceeded | `504` | No |
| ComfyUI rejects job / reports error / no usable output | `502` | No |
| Validated image cannot be stored | `500` | No row; committed file cleaned up |
| Success | `201` | Yes |

Operational consequences:

- **No failed-generation audit trail.** The `failed` status choice is not used because no row is created on failure.
- **Timeout does not cancel the ComfyUI job.** The project documentation explicitly states the queued job keeps running after Django returns `504`.
- **No idempotency.** A retry after a timeout can generate a second image; a retry after a lost success response can generate a duplicate.
- **No throttling/concurrency cap.** Multiple authenticated requests can queue GPU work and occupy web workers.

### 7.10 Real-world verification status

`docs/COMFYUI.md:7-30` records the project's own verification position:

- The HTTP contract was verified from ComfyUI's official source.
- ComfyUI was **not running** at `http://127.0.0.1:8188`.
- No ComfyUI installation or Stable Diffusion checkpoint was found.
- No real image was generated.
- No model was benchmarked.
- No claim is made that a specific model/settings combination fits in 4 GB VRAM.
- Automated tests use a fake HTTP session and fake image response.

In the current settings, `COMFYUI_CHECKPOINT = ""` by default (`config/settings.py:348`). With an empty checkpoint, `_build_workflow` raises `ComfyUIConfigurationError`, and the API returns `503 "Image generation is not configured."` This is the **default runtime behaviour** unless an operator installs a model and sets the checkpoint.

Therefore:

- **Implemented:** workflow construction, HTTP polling, download validation, persistence.
- **Test-authored:** client behaviour with fakes.
- **Verified by execution in this audit:** no.
- **Operational by default:** no.
- **Production-ready:** no.

### 7.11 AI safety and privacy analysis

Positive controls:

- The journal body is never sent to ComfyUI.
- Prompt length and numeric bounds are server-enforced.
- Unknown request fields are ignored, so clients cannot inject sampler or workflow parameters.
- Provider URL/workflow/paths are not returned to the client.
- Provider error text is not returned or logged.
- Generated metadata is stripped and the result is always stored as PNG.
- Generated images are labelled as AI-generated in the UI.
- The prompt guidance discourages names and private details about real people.
- The user must explicitly consent before generation begins.

Residual risks:

- **No prompt moderation/filtering.** A user can submit arbitrary text within 1000 characters. Whether the local model produces harmful content is a model/product-policy issue; Module 4 implements no classifier or blocklist.
- **No output safety classification.** The server validates format/dimensions/metadata, not semantic content.
- **No user-visible provenance of generation settings.** Seed/steps/size are not stored per image, so reproducibility is limited.
- **No cancellation.** Closing the browser does not stop the ComfyUI job.
- **No rate limit.** A single authenticated user can monopolize the GPU and Django worker pool.
- **Prompt/body boundary is good, but summary-based prompts can still contain personal content** if Module 3 stored it in `illustration_prompt`. Module 4 treats that stored value as user-approved by selection; it does not re-check its contents beyond length.

---

## 8. Provenance, Journal Memories, and Summaries

### 8.1 What provenance exists

| Provenance | Stored on | Established by |
| --- | --- | --- |
| Owner | `MediaFile.owner` | Server on upload/generation |
| Journal link | `JournalEntry.photos` M2M | Generation only: `journal_entry.photos.add(media)` |
| Summary link | `MediaFile.summary` FK | Generation only, when a summary is selected |
| Provider | `MediaFile.provider` | Generation (`"comfyui"`) |
| Model | `MediaFile.model` | Generation (checkpoint name) |
| Prompt | `MediaFile.prompt` | Generation (resolved prompt) |
| Favorite | `MediaFile.is_favorite` | User PATCH |
| Collections | `MediaCollection.items` M2M | User POST/DELETE |

### 8.2 Serialization of provenance

- `journal_entries`: `{id, title}` list, read-only.
- `journal_entry_id`: first linked entry PK or `null`.
- `summary_id`: nullable integer.
- `provider`, `model`: read-only strings.
- `collection_ids`: list of collection PKs.
- The detail dialog shows journal links (to `/app/journal`), summary link (to `/app/summaries`), provider/model, created/updated timestamps, and AI disclosure when `media_type === "ai_generated"`.

### 8.3 Journal integration details

- `get_journal_entry(user, entry_id)` filters by `user`, loads only `id`, `title`, `summary_text`.
- `build_journal_prompt` normalizes whitespace and truncates to the configured prompt length.
- The journal list used by the page is Module 1's owner-scoped `GET /api/journal/entries/`. The frontend `journalApi.listAll` follows pagination until `next` is null (100 per page).
- The timeline uses `entry.photos` to attach media to journal events.
- The journal dialog shows the entry title, full body text, recap, sentiment, linked summaries, and linked media. This is user-facing display of the user's own data, not an AI transmission.

### 8.4 Summary integration details

- The page loads `GET /api/summaries/` (owner-scoped Module 3 list).
- Selecting a summary pre-fills the journal entry when `summary.journal_entry_id` is present.
- Selecting a journal entry clears the summary if it does not belong to that entry.
- The client mirrors the server's precedence in `artHelpers.resolveArtPrompt`.
- A summary with an empty `illustration_prompt` and no manual prompt is blocked client-side and server-side.
- The summary's `illustration_prompt` is used exactly as stored; Module 4 does not regenerate it.
- Module 3's summary detail dialog links to `/app/media?summary_id=…&journal_entry_id=…`; these query parameters are **selection hints only** and are revalidated by the server.

### 8.5 Gaps

- **Uploaded media cannot be linked to journal/summary via Module 4.** The upload serializer ignores provenance fields, and no endpoint adds an existing media item to `JournalEntry.photos`.
- **Only the first journal link is exposed as `journal_entry_id`.** The M2M permits multiple links, but the convenience field collapses them.
- **No generation settings provenance.** Width/height/steps/seed are not stored.
- **No audit record for failed generation.**
- **No direct UI to view ComfyUI job status**, because generation is synchronous and either returns a stored image or a safe error.

---

## 9. Gallery, Search, Filtering, and Timeline

### 9.1 Page structure

`MediaLibraryPage` at `/app/media`:

- `PageHeader`: eyebrow "Visual archive", title "Media library", description, actions "Upload a photo" and "Generate an illustration".
- Library summary (when media exist): All media, Original photos, AI illustrations, Favorites.
- Dismissible notice area for success/error messages.
- `CollectionsPanel`.
- View switch: Gallery / Timeline, with counts.
- Gallery or Timeline.
- "Two ways to add an image" studio section: upload panel and generation panel.
- Detail dialog, delete confirmation, collection form dialog, collection delete confirmation.

### 9.2 Gallery

- Displays cards via `MediaCard`.
- Search by:
  - prompt text;
  - media ID;
  - summary ID;
  - linked journal entry ID or title.
- Type filter: all / original / AI-generated.
- Sort: newest / oldest.
- Favorites-only filter (shared state with the timeline).
- Collection scope: when a collection is active, only media with that `collection_id` is shown; breadcrumb returns to all media.
- Count: "X of Y shown".
- Empty states:
  - no media at all;
  - no media in the collection;
  - no favorites;
  - no matches for filters.
- `MediaImage` degrades to a labelled placeholder if an image fails to load.
- Cards show type badge, favorite button, prompt/description, ID, date, view, remove-from-collection (when scoped), and delete.

### 9.3 Timeline

`MemoryTimeline` + `timelineHelpers`:

- Merges:
  - journal events (`entry.created_at`);
  - media events (`media.created_at`).
- Each journal event carries:
  - linked media from `entry.photos`;
  - related summaries grouped by `journal_entry_id`;
  - an excerpt from `entry.summary_text`, else the first summary text, else `entry.text`.
- Each media event carries:
  - linked journal entries that exist in the loaded journal list;
  - the summary object if `summary_id` is loaded.
- Filters:
  - memory type (all / journal / original / AI);
  - text search across media prompt/ID/type/provider/model/summary ID/linked entry titles and journal title/body/recap/sentiment/summary texts/linked media prompts;
  - date range with invalid-range warning;
  - newest/oldest order;
  - favorites-only;
  - active collection scope;
  - "Clear filters"/reset.
- Grouping: local calendar day, with "Undated" fallback.
- Paging: 20 events initially, "Show more memories" increments by 20.
- Partial failures:
  - media failure + journal success → warning + journal events still visible;
  - journal failure + media success → warning + media still visible;
  - summaries failure → warning; links/excerpts may be incomplete;
  - all sources empty/failed → blocking error or empty state.
- Journal dialog:
  - full title, date/time, sentiment, headline recap, full body, related summaries, linked media thumbnails;
  - opening media switches to the media detail dialog.
- Focus behaviour:
  - generation result "Open source memory" resolves the journal entry (from `journal_entry_id` or the summary's entry), switches to timeline, and opens that journal dialog;
  - if the journal data is unavailable, it falls back to the media detail dialog.

Important behavioural choices:

- Favorites-only hides journal-only events, because favorites are properties of images, not journal entries.
- A collection with no media shows "No memories in this collection", even if journal entries exist, because journal events are only included when they have linked media in that collection.
- The timeline adds no network requests; it reuses the page's loaded arrays.
- The timeline search includes `entry.text` in the browser. That is the user's own already-loaded content; it is **not** sent to ComfyUI.

### 9.4 Accessibility and UX

Observed implementation details:

- Explicit `<label>`/`FormField` associations for search, type, dates, order, memory type, prompt, steps, seed.
- `aria-pressed` on view-switch and favorites controls.
- `aria-live="polite"` for generation result and timeline loading status.
- `role="status"` for counts and notices; `role="alert"` for error notices.
- Dialogs (`Modal`, `ConfirmDialog`) with titles and actions; delete uses `alertdialog` in tests.
- Empty states with actionable buttons.
- Images have meaningful alt text derived from type/prompt/id.
- `MediaImage` fallback uses `role="img"` and `aria-label`.
- Client-side counters announce prompt character length.
- The UI is English; there is no i18n layer in Module 4.

### 9.5 Scalability observations

- Media list is unpaginated.
- Collections list is unpaginated.
- Journal entries are loaded **all pages** until exhausted, then filtered client-side.
- Summaries are loaded in full (`GET /api/summaries/`).
- Timeline filtering/sorting/grouping is all in memory.
- No virtualization; 20-item timeline page reduces DOM size, but the source arrays remain full.
- For a small personal library this is acceptable; for thousands of entries it will increase payload, memory, and render cost.

---

## 10. Collections, Favorites, and Media Lifecycle

### 10.1 Favorites

Backend:

- `PATCH /api/media/{id}/favorite/` with `{"is_favorite": true|false}`.
- `get_object_or_404(MediaFile, pk=pk, owner=request.user)`.
- `FavoriteUpdateSerializer` requires a boolean.
- Saves only `is_favorite` and `updated_at`.
- Returns the full serialized media item.

Frontend:

- Optimistic update through `patchMedia`, followed by server response reconciliation.
- Rollback to the previous value if the request fails.
- Per-item busy IDs prevent double submission.
- Success/error notice.
- Favorites-only filter and favorites count are shared across gallery and timeline.
- Favorite button appears on cards, detail dialog, generation result, and timeline media cards.

### 10.2 Collections

Backend:

- `GET/POST /api/media/collections/`.
- `GET/PATCH/DELETE /api/media/collections/{id}/`.
- `POST /api/media/collections/{id}/items/` with `media_id`.
- `DELETE /api/media/collections/{id}/items/{media_id}/`.
- All queries filter by owner.
- Name trimming and max length 80; description max 500.
- Case-insensitive duplicate check per owner (`name__iexact`).
- Item count via prefetched `items`.
- Adding already-present media returns `200` and does not duplicate the join row.
- Removing non-member media returns `204` (idempotent).
- Deleting a collection removes only grouping/join rows.
- Deleting media removes its collection memberships via the M2M, but leaves the collection.

Frontend:

- Collections panel with create/rename/delete.
- Confirmation for delete explains that images are not deleted.
- Detail dialog membership checkboxes support multi-collection membership.
- Active collection scopes gallery and timeline.
- Removing from the active collection is available from the card.
- Counts are updated locally after membership changes and media deletion.
- Collection form preserves input and shows server validation errors (e.g., duplicate name) without closing.

### 10.3 Media deletion lifecycle

1. User opens detail or card and chooses Delete.
2. `ConfirmDialog` explains the row and file consequences.
3. `DELETE /api/media/{id}/`.
4. Server:
   - captures file name and storage before deleting;
   - deletes the row inside `transaction.atomic()`;
   - schedules `transaction.on_commit` cleanup;
   - cleanup skips deletion if `MediaFile.objects.filter(file=file_name).exists()`;
   - logs a warning if storage deletion fails.
5. Client:
   - removes the item from the list;
   - decrements collection counts for collections containing it;
   - closes the dialog;
   - shows a success notice.

Residual risks:

- orphan file if storage deletion fails;
- a concurrent new row referencing the same file name (unlikely with UUID names) could prevent cleanup by design;
- no soft delete/undo.

### 10.4 Data-integrity observations

- The DB uniqueness on collection name is case-sensitive while the serializer check is case-insensitive. Under concurrency, two requests could pass the serializer check with case-variant names, depending on DB collation.
- `item_count` is computed from prefetched items; it is a read-time convenience, not a denormalized counter, so it stays correct.
- `MediaFile.status` is effectively always `succeeded`; `pending`, `processing`, and `failed` are unused in current code.
- `MediaCollection` is not registered in admin.

---

## 11. Frontend Implementation and State Management

### 11.1 Routing and access

- Route: `app/media` inside `RequireAuth` → `AppLayout` (`frontend/src/app/router.tsx:61-79`).
- Navigation entry: "Media library" (`frontend/src/layouts/AppLayout.tsx:18`).
- Dashboard links to `/app/media`.
- Summary detail dialog links to `/app/media?summary_id=…&journal_entry_id=…`.

### 11.2 Data layer

`mediaApi` (`frontend/src/services/media.ts`) wraps every Module 4 endpoint:

- `list`, `get`, `upload`, `updatePrompt`, `remove`, `setFavorite`, `generate`;
- collection list/create/get/update/remove;
- add/remove collection items.

`apiClient` (`frontend/src/services/apiClient.ts`):

- Always sends `credentials: "include"`.
- On `POST`/`PUT`/`PATCH`/`DELETE`:
  - ensures a CSRF cookie exists by calling `GET /api/accounts/csrf/` once;
  - reads `csrftoken` from `document.cookie`;
  - adds `X-CSRFToken`.
- De-duplicates concurrent CSRF bootstrap requests.
- Supports `FormData` pass-through for uploads.
- JSON-encodes other bodies.
- Treats `204` as `undefined`.
- Parses JSON or falls back to text.
- Throws `ApiError(status, data)` for non-2xx.
- `apiUrl` respects `VITE_API_BASE_URL`, otherwise same-origin.

`isRetryableGenerationError` returns true for `502`, `503`, `504`, and `TypeError` (network).

### 11.3 Page state

`MediaLibraryPage` uses local React state (no global store). Major state groups:

- media list + load state/errors + reload key;
- journal list + loading/error + reload key;
- summaries list + loading/error + reload key;
- collections + load state/error + reload key;
- filters: type, query, sort, view, favorites, active collection;
- timeline focus;
- selected media and delete confirmation;
- collection dialog/delete state;
- favorite busy IDs, membership busy IDs, removal busy IDs;
- notices.

Loading is performed in independent `useEffect` hooks with `ignore` flags to avoid state updates after unmount. There is no `AbortController`; in-flight requests are allowed to finish and are ignored.

### 11.4 Mutation strategy

- Upload/generation: prepend returned media and reset collection/favorites filters.
- Prompt update: replace item and selected detail copy.
- Favorite: optimistic patch with rollback.
- Collection create/rename/delete: update collection array and affected media `collection_ids`.
- Membership: optimistic? The implementation calls the API and then reconciles; busy IDs prevent duplicate toggles. It updates membership counts and selected item.
- Media deletion: remove item, decrement collection counts, close dialog, notice.
- Collection deletion: remove collection, strip its ID from media and selected item, clear active collection if needed.

### 11.5 Generation form

`GenerateImageForm`:

- Props receive journal/summary data and loading/error states from the page.
- Three visual steps:
  1. choose memory (summary and journal selectors + preview);
  2. review prompt (textarea, resolved prompt preview, "Use this prompt", examples, character counter);
  3. choose artwork (size radios, advanced steps/seed, consent checkbox).
- `validateSource` mirrors key server rules:
  - at least one prompt/summary/journal;
  - prompt length;
  - selected journal exists if lists loaded successfully;
  - selected summary exists;
  - summary/journal pairing;
  - summary has an illustration prompt when no manual prompt;
  - journal has title/recap when no manual prompt;
  - steps in range;
  - seed non-negative integer.
- `runGeneration`:
  - returns early if `inFlight.current` or no consent;
  - validates;
  - omits blank prompt and default steps;
  - includes width/height always;
  - includes seed only if present;
  - uses `inFlight` ref to block double clicks before state renders;
  - normalizes errors and classifies failure.
- Result panel:
  - image with fallback;
  - AI disclosure;
  - prompt text;
  - source title and link hints;
  - provenance links to summary/journal;
  - type/model/stored time;
  - favorite, view details, open source memory.

### 11.6 Error classification

`artHelpers.classifyGenerationFailure`:

| Input | Classification | Guidance summary |
| --- | --- | --- |
| `TypeError` | network | Could not reach MEMORA; check connection |
| `503` with "not configured" | configuration | Set `COMFYUI_CHECKPOINT` and restart Django |
| other `503` | unavailable | Start local ComfyUI at `COMFYUI_BASE_URL` |
| `504` | timeout | Try smaller size/fewer steps; nothing saved |
| `502` | failed | Check checkpoint/workflow; nothing saved |
| other | null | Generic form errors still shown |

### 11.7 Front-end observations

- The page is large (1,292 lines) and owns many concerns. It is readable but is a maintainability hotspot.
- Client limits duplicate server constants in `mediaHelpers.ts`. The comment explicitly says the server remains authoritative. This is an intentional mirror, but the two must be kept in sync.
- The UI cannot cancel an in-flight generation; the control is disabled until the request resolves.
- There is no client-side timeout; it relies on the server's 180-second bound and the browser/fetch behaviour.
- The timeline's "Open source memory" path is robust: it falls back to the media detail dialog if the journal entry is not loaded.
- The page correctly resets filters after upload/generation so the new item is visible.

### 11.8 Authored front-end tests

- `MediaLibraryPage.test.tsx`: 45 tests covering list rendering, filters, upload multipart, generation payloads, query-param hints, validation, retry, partial source failure, AI disclosure, provenance, consent, double-click guard, prompt length, memory preview, summary preview, advanced options, configuration error, favorites, source memory link, delete, prompt PATCH, empty state, image fallback, collection CRUD, collection membership, collections failure, timeline merge/filter/date/favorites/collection scope/partial failure.
- `timelineHelpers.test.ts`: 15 tests.
- `artHelpers.test.ts`: 15 tests.

These were **not executed** during this audit.

---

## 12. Authentication, Authorization, Session, and CSRF

### 12.1 Authentication model

- DRF default authentication: `rest_framework.authentication.SessionAuthentication` (`config/settings.py:392-399`).
- Default permission: `IsAuthenticated`.
- Every Module 4 view declares `permission_classes = [IsAuthenticated]` explicitly.
- There is no JWT, bearer token, API key, or OAuth in Module 4.
- The SPA authenticates through the accounts API/session; Module 4 relies on the session cookie.

### 12.2 Authorization model

Authorization is implemented by **query scoping**, not by a per-object permission class:

- Media list/detail/delete: `MediaFile.objects.filter(owner=request.user)`.
- Favorite: `get_object_or_404(MediaFile, pk=pk, owner=request.user)`.
- Collections: `MediaCollection.objects.filter(owner=request.user)`.
- Collection item add: both collection and media re-fetched with `owner=request.user`.
- Generation journal: `JournalEntry ... .get(pk=..., user=user)`.
- Generation summary: `Summary ... .get(pk=..., owner=user)`.
- Collection serializer media ID: existence check with owner.

Consequences:

- Foreign IDs generally produce `404` or generic “not found” validation errors.
- There is no shared object-permission class; correctness depends on every queryset and `get_object_or_404` staying owner-scoped. Tests are authored to assert this for media, favorites, collections, and generation IDs.

### 12.3 CSRF flow

1. The SPA may not have a CSRF cookie on first unsafe request.
2. `apiClient.ensureCsrfCookie()` calls `GET /api/accounts/csrf/` with `credentials: include`.
3. Django's `ensure_csrf_cookie` sets `csrftoken`.
4. The client reads the cookie via `document.cookie` and sends `X-CSRFToken`.
5. DRF's `SessionAuthentication` enforces CSRF for unsafe methods.
6. `CSRF_FAILURE_VIEW = "config.views.csrf_failure"` logs method/path/reason and renders `403_csrf.html`.

Relevant settings (`config/settings.py:425-462`):

| Setting | Value |
| --- | --- |
| `SESSION_COOKIE_SAMESITE` | `Lax` |
| `SESSION_COOKIE_SECURE` | defaults to `IS_PRODUCTION` |
| `SESSION_COOKIE_HTTPONLY` | `True` |
| `CSRF_COOKIE_HTTPONLY` | `False` (SPA must read it) |
| `CSRF_COOKIE_SAMESITE` | `Lax` |
| `CSRF_COOKIE_SECURE` | defaults to `IS_PRODUCTION` |
| `CSRF_TRUSTED_ORIGINS` | localhost/127.0.0.1 on ports 3000, 3001, 5173 by default |

`CORS_ALLOW_CREDENTIALS = True` with explicit allowed origins.

### 12.4 Same-origin development proxy

`frontend/vite.config.ts` proxies:

- `/api` → `http://127.0.0.1:8000`
- `/media` → `http://127.0.0.1:8000`
- `/accounts` → `http://127.0.0.1:8000`
- `/people` → `http://127.0.0.1:8000`

Port 3000 is fixed with `strictPort: true`. This keeps the browser on one origin, so session/CSRF cookies are first-party and the CSRF Origin check can match. The comments explicitly preserve the Host header for that purpose.

### 12.5 Media file requests

- `<img>` loads `/media/...` with a normal GET.
- No CSRF header is needed for GET.
- In `DEBUG`, Django serves the file through `static()` **without authentication** (`config/urls.py:120-126`).
- The media URL is not an authorization check. It is a capability URL: anyone who knows it can read the file in `DEBUG`.
- In production, Django does not serve `/media/` unless a web server/reverse proxy/storage backend is configured. That delivery design is unresolved.

### 12.6 CSRF/auth assessment

Positive:

- Session cookies are HttpOnly.
- CSRF cookie is intentionally readable but SameSite `Lax`, secure in production, and echoed in a header (double-submit pattern).
- All unsafe Module 4 calls go through the shared client that attaches the token.
- CSRF failures are logged and rendered safely.
- No token or secret is placed in `localStorage` by Module 4.
- The Vite proxy avoids third-party cookie complexity in development.

Limits / caveats:

- CSRF protection does not protect the unauthenticated `/media/` file route in `DEBUG`.
- If `VITE_API_BASE_URL` points to a different origin without a proxy, the CSRF cookie may not be readable by the SPA; `csrf.ts` documents this. The default is same-origin.
- There is no per-session or per-object token beyond Django's standard CSRF.
- The security of the session depends on the accounts module and deployment (HTTPS, cookie settings), which is outside Module 4 but relevant to the whole system.
- No Module 4 CSRF test was executed here. The accounts test suite contains CSRF tests, but that is outside this report's execution scope.

---

## 13. Security Audit

### 13.1 Method

Static review of:

- authentication/permission declarations;
- owner-scoped querysets and object lookups;
- writable fields and mass-assignment paths;
- file upload validation and storage;
- media serving;
- ComfyUI URL/workflow/path handling and response validation;
- error responses and logging;
- CSRF/session/CORS settings;
- client rendering of user-controlled values;
- rate limiting, quotas, pagination, and resource controls.

No dynamic penetration test, fuzzing, load test, or production configuration review was performed. “No Critical finding” means none was confirmed by this static review, not that the system is vulnerability-free.

### 13.2 Findings table

| ID | Severity | Area | Finding | Evidence | Impact | Status |
| --- | --- | --- | --- | --- | --- | --- |
| SEC-01 | **High** (privacy; deployment-dependent) | Stored media access | `/media/` is served by Django without authentication when `DEBUG=True`; file URLs are unguessable capability URLs, not owner-scoped access control. | `config/urls.py:120-126`; `docs/API_CONTRACT.md` §3.5 | Anyone who obtains a URL (logs, referrer, shared link, browser history) can read the private image while the dev route is active. Production delivery is undefined. | Known/documented; unresolved |
| SEC-02 | **High** (availability/resource) | Generation endpoint | No DRF throttle, concurrency cap, or queue on `POST /api/media/generate/`; each request blocks a Django worker for up to 180 s while polling local ComfyUI. | `views.py:108-204`; `comfyui.py:268-277`; `config/settings.py:392-399`; API contract §3.5 | An authenticated user can monopolize web workers and GPU queue, degrade service for others, and cause long request pile-ups. | Not implemented |
| SEC-03 | **Medium** (privacy) | Upload metadata | Original uploads are stored byte-for-byte unchanged, preserving EXIF/GPS/ICC/device metadata. | `serializers.py:164-167`; API contract §3.5 caveat | Location/device information may leak if a file URL or downloaded file is shared. | Documented; not implemented |
| SEC-04 | **Medium** (resource/storage) | Upload quota | No per-user quota, disk accounting, or upload rate limit; only per-file size/pixel caps. | `MediaFileListCreateView`; settings have no throttle/quota | An authenticated user can exhaust disk with repeated 10 MB uploads. | Not implemented |
| SEC-05 | **Medium** (availability/cost) | Generation timeout | A `504` does not cancel the ComfyUI job; the queued job continues and can consume GPU after the HTTP request ends. | `docs/COMFYUI.md:145-147`; `comfyui.py` deadline logic | Retries/timeouts can pile up GPU work, especially on a 4 GB card. | Documented; not implemented |
| SEC-06 | **Medium** (integrity/cost) | Idempotency | Generation POST is not idempotent; repeated/retried requests create separate images. Client guard is per-tab only. | API contract §3.5; `GenerateImageForm` in-flight ref | Duplicate storage, GPU use, and user confusion after a lost response or timeout retry. | Documented; not implemented |
| SEC-07 | **Low** (data integrity) | Collection uniqueness | Case-insensitive duplicate check is done in the serializer; the DB unique constraint is case-sensitive. Concurrent requests could create case-variant duplicates. | `serializers.py:256-272`; `models.py:97-102` | Inconsistent collection names; confusing UX. | Partially mitigated |
| SEC-08 | **Low** (performance/availability) | Pagination | Media and collection list endpoints are unpaginated; timeline loads all journal pages and filters client-side. | `views.py:54-66`, `224-238`; `journal.ts:23-33` | Large libraries create large responses/memory use; slower page loads. | Not implemented |
| SEC-09 | **Low** (housekeeping) | File cleanup | If storage deletion fails after a media row is deleted, the file is orphaned; the request still returns `204`. | `views.py:43-51`, `90-105` | Disk leaks over time; no data exposure by itself. | Best-effort; documented in code |
| SEC-10 | **Low** (product/policy) | Prompt moderation | No automated prompt moderation or output safety classification; only length/ownership/numeric bounds. | `serializers.py:337-448`; `comfyui.py` | The local model could be asked to produce harmful content; a governance/product risk, not a code exploit. | Not implemented |
| SEC-11 | **Low** (operational visibility) | Failed generations | Failed generations create no row and no structured exception log; only request metadata is logged. | `views.py:124-163`; API contract §3.5; `docs/COMFYUI.md:282-283` | Operators cannot audit failure rates or correlate user reports. | Not implemented |
| SEC-12 | **Informational** (positive) | Authorization | All media/collection/favorite/membership queries are owner-scoped; foreign IDs return 404/generic errors. | `views.py`; `serializers.py:345-401`; `journal_context.py` | Strong IDOR resistance in inspected paths. | Implemented |
| SEC-13 | **Informational** (positive) | Upload validation | Decoded format allowlist, animation rejection, byte cap, pixel cap, empty-file rejection, server-generated filename. | `serializers.py:128-168` | Reduces malformed/misleading uploads. | Implemented |
| SEC-14 | **Informational** (positive) | Output validation | Content-type check, size cap, exact dimensions, full decode, metadata clear, PNG re-encode. | `comfyui.py:135-198`, `456-541` | Limits malicious/oversized/provider-metadata outputs. | Implemented |
| SEC-15 | **Informational** (positive) | ComfyUI path safety | Output must be `type=output`; filename/subfolder traversal parts rejected; no redirects. | `comfyui.py:81-132`, `469-474` | Reduces local file-read/SSRF-style abuse through ComfyUI's `/view`. | Implemented |
| SEC-16 | **Informational** (positive) | Prompt privacy | Journal body `text` never loaded/sent for generation; only title + recap. | `journal_context.py:17-49` | Limits private journal exposure to the local model. | Implemented |
| SEC-17 | **Informational** (positive) | Logging privacy | Generation logs contain user ID, size, steps, prompt character count, journal/summary ID; not prompt text or provider bodies. | `views.py:124-134` | Reduces accidental personal-data leakage to logs. | Implemented |
| SEC-18 | **Informational** (positive) | CSRF/session | Session auth, CSRF bootstrap, `X-CSRFToken`, HttpOnly session cookie, SameSite Lax, secure cookies in production defaults, custom failure view. | `config/settings.py:425-462`; `config/views.py:28-35`; `apiClient.ts` | Standard Django/DRF CSRF protection for unsafe API calls. | Implemented; not dynamically tested here |
| SEC-19 | **Informational** (privacy/admin) | Admin exposure | `MediaFile` admin search includes `prompt`; staff can read user prompts. `MediaCollection` is not registered. | `apps/media_library/admin.py` | Expected admin capability; requires staff-access/privacy policy. | Implemented as admin |
| SEC-20 | **Informational** (deployment) | Data at rest | SQLite + local filesystem; no encryption-at-rest configuration in Module 4. | `config/settings.py:193-198`, `330-336` | Host/disk compromise exposes media and metadata. Deployment responsibility. | Not addressed in code |

### 13.3 Attack-surface walkthrough

#### Object-level authorization (IDOR)

- Media IDs: owner filter on list/detail/delete/favorite.
- Collection IDs: owner filter on detail/update/delete/items.
- Media ID inside collection item: owner check before add.
- Journal/summary IDs in generation: owner-scoped ORM lookups.
- Foreign IDs produce `404` or generic “not found” messages, not existence confirmation.

**Assessment:** strong in the inspected code. The main residual risk is future code paths that forget the owner filter, since there is no central object-permission class.

#### File paths and traversal

- Stored path is server-generated from owner ID, date, and UUID.
- Upload filename is replaced with `upload.ext`.
- ComfyUI output filename/subfolder are validated against control characters and separators.
- `/view` redirects are disabled.
- Filesystem paths are never serialized.

**Assessment:** strong. The media URL still exposes the owner ID, but not a filesystem path.

#### CSRF

- State-changing API calls require CSRF under session authentication.
- Token bootstrap is same-origin in development.
- CSRF cookie is readable by JavaScript by design.
- Unauthenticated `/media/` GET is not a state-changing route and does not need CSRF, but it is also not access-controlled.

**Assessment:** standard and coherent for the SPA. No bypass found in inspected code.

#### XSS

- React escapes text and attributes.
- Prompt text is rendered as text, not HTML.
- Image URLs come from the server serializer, not user-supplied HTML.
- `href` values are fixed app routes.
- No `dangerouslySetInnerHTML` was observed in the Module 4 components read.

**Assessment:** no XSS sink identified in Module 4 front-end code. This is not a full application-wide XSS audit.

#### SQL injection

- All database access uses Django ORM filters/lookups; no raw SQL was observed in Module 4.

**Assessment:** no SQL injection sink identified in Module 4 code.

#### SSRF

- The only outbound target is `COMFYUI_BASE_URL`, a server-side setting, not a client-controlled value.
- Default is loopback.
- Base URL scheme/netloc validated.
- `trust_env=False` avoids environment proxy routing.

**Assessment:** no user-controlled SSRF in Module 4. If an operator sets an attacker-controlled base URL, that is a configuration compromise, not an API input issue.

#### Resource exhaustion

- No throttle/concurrency/queue.
- Synchronous 180 s requests.
- No upload quota.
- No pagination.
- ComfyUI job continues after timeout.

**Assessment:** the most significant practical availability risk for a multi-user or internet-exposed deployment.

#### Privacy

- Journal body excluded from AI.
- Prompt text not logged.
- Generated metadata stripped.
- Original upload metadata preserved.
- Media files unauthenticated in `DEBUG`.
- Admin can search prompts.

**Assessment:** thoughtful defaults, with two notable residual privacy gaps: original EXIF/GPS and unauthenticated file delivery in development.

#### Secrets

- Module 4 code contains no API keys or tokens.
- ComfyUI has no credential variables in the documented configuration.
- The report does not reproduce any `.env` value.
- `.env` is loaded by settings, and the repository's prior audit context indicates `.env` is untracked; this report does not re-verify repository hygiene beyond Module 4.

### 13.4 Severity interpretation

- **Critical:** would allow unauthenticated compromise of all users/data or remote code execution. None confirmed.
- **High:** significant privacy/availability impact under realistic use. SEC-01 and SEC-02 qualify.
- **Medium:** meaningful privacy/resource/integrity risk with mitigations or prerequisites. SEC-03 to SEC-06.
- **Low:** limited impact, edge case, or operational hygiene. SEC-07 to SEC-11.
- **Informational:** controls or observations without a confirmed vulnerability. SEC-12 to SEC-20.

---

## 14. Error Handling, Logging, and Observability

### 14.1 Backend error mapping

| Layer | Condition | Response |
| --- | --- | --- |
| Upload | Invalid decoded image | `400` field error on `file` |
| Upload | Unsupported format | `400` “Unsupported image format…” |
| Upload | Empty/oversized/pixel cap/animated | `400` field error |
| Upload | DB/storage save failure | Error from serializer; committed file cleanup; no false success |
| Detail/update | Foreign/missing ID | `404` |
| Update | Prompt too long | `400` field error |
| Generation | Invalid prompt/context/size/steps/seed | `400` |
| Generation | Not authenticated | `403` (session auth) |
| Generation | ComfyUI not configured | `503` safe detail |
| Generation | ComfyUI unavailable | `503` safe detail |
| Generation | Timeout | `504` safe detail |
| Generation | Generation/invalid output | `502` safe detail |
| Generation | Storage failure | `500` safe detail; no row |
| Delete | Storage cleanup failure | `204`; warning logged |
| Collections | Duplicate name | `400` field error |
| Collections | Foreign/missing collection/media | `404` or `400` “Media not found.” |
| CSRF failure | Missing/expired token | `403` custom page + warning log |

### 14.2 Front-end error handling

- `normalizeApiError` extracts `detail`, form errors, and field errors.
- Upload form shows `file` field errors and form errors.
- Generation form shows field errors for prompt/journal/summary/steps/seed and a separate failure panel with actionable guidance.
- `classifyGenerationFailure` distinguishes network, configuration, unavailable, timeout, and failure.
- Retry button appears for `502`/`503`/`504`/`TypeError`.
- Gallery load failure shows an alert and retry.
- Collections load failure shows an alert and retry in the panel; detail membership shows a concise “could not load” message.
- Journal/summary load failures show warnings and retry actions in the generation form.
- Timeline partial failures show warnings while preserving whichever sources loaded.
- Favorites are optimistic with rollback and an error notice.
- Delete/collection operations keep the dialog open on error and show the error.
- Success notices are dismissible.

### 14.3 Logging

Observed backend logging:

- `logger.info` at generation request start with:
  - `user_id`
  - width × height
  - steps
  - prompt character count
  - journal entry ID
  - summary ID
- `logger.warning` when stored-file cleanup fails (media ID only).
- `logger.warning` when unsaved file cleanup fails (no user content).
- `logger.warning` in the custom CSRF failure view with method, path, reason.
- `logger.warning` for invalid email verification links (accounts, outside Module 4).

Not logged:

- prompt text;
- journal body;
- provider response bodies;
- filesystem paths;
- tokens/session cookies.

### 14.4 Observability gaps

- Failed generation exceptions are converted to safe responses but are **not logged with their cause**. Operators see only the initial request log, not why it failed.
- No metrics, tracing, or structured audit log for generation success/failure, duration, or queue wait.
- No persisted `failed` rows, so the database cannot answer “how many generations failed?”
- No health endpoint or ComfyUI status check is used by Module 4.
- No alerting for disk usage, orphan files, or repeated 503/504 responses.
- Admin can inspect media rows but not generation failures.

### 14.5 Error-message safety

- Provider details, stack traces, workflow contents, and paths are not returned to the client.
- Validation messages are user-level and do not confirm foreign record existence.
- The client displays server `detail` strings directly in some cases; those strings are authored server-side and safe.
- The CSRF failure page is rendered only when `DEBUG=False`; in `DEBUG`, Django's debug page may be used. This is a development behaviour, not a production leak.

---

## 15. Testing and Verification Status

### 15.1 Test inventory (source inspection only)

| Suite | File | Test cases | Focus |
| --- | --- | --- | --- |
| `ComfyUIClientTests` | `apps/media_library/tests.py` | 41 | Submit/poll/download, sanitization, timeouts, unsafe paths, content types, sizes, checkpoints, statuses |
| `ComfyUIValidationTests` | `apps/media_library/tests.py` | 18 | Base URL, output references, workflow placeholders, sanitize helpers, JSON parsing |
| `GenerateImageApiTests` | `apps/media_library/tests.py` | 30 | Ownership, prompt precedence, limits, logs, safe errors, cleanup, config |
| `MediaFileModelTests` | `apps/media_library/tests.py` | 13 | Storage path, defaults, provenance, delete behaviour, ordering, uniqueness |
| `JournalContextTests` | `apps/media_library/tests.py` | 7 | Owner-scoped lookup, prompt construction, privacy, truncation |
| `MediaUploadApiTests` | `apps/media_library/tests.py` | 16 | Validation, spoofing, ownership, cleanup, list scoping |
| `MediaFileDetailApiTests` | `apps/media_library/tests.py` | 11 | Retrieve/update/delete, ownership, prompt-only updates, cleanup |
| `MediaRouteTests` | `apps/media_library/tests.py` | 4 | Route shadowing, removed mock endpoint, integer IDs, collection/favorite routes |
| `FavoriteApiTests` | `apps/media_library/tests.py` | 4 | Persistence, boolean validation, owner scope, anonymous |
| `MediaCollectionApiTests` | `apps/media_library/tests.py` | 10 | CRUD, validation, duplicates, counts, ownership, delete leaves media |
| `MediaCollectionItemApiTests` | `apps/media_library/tests.py` | 9 | Multi-collection, idempotency, foreign IDs, delete semantics |
| **Backend total** | | **155** | |
| `MediaLibraryPage` | `frontend/src/features/media-library/pages/MediaLibraryPage.test.tsx` | 45 | UI/API integration with mocked fetch |
| `timelineHelpers` | `frontend/src/features/media-library/timelineHelpers.test.ts` | 15 | Merge, filter, date, grouping |
| `artHelpers` | `frontend/src/features/media-library/artHelpers.test.ts` | 15 | Prompt precedence, failure classification |
| **Frontend total** | | **75** | |

The backend tests use:

- `FakeHTTPResponse`, `FakeSession`, `FakeClock` helpers;
- `StubComfyUIClient` for API tests;
- Django `TestCase`/`APITestCase`/`SimpleTestCase`;
- no real ComfyUI, GPU, checkpoint, network, or credits, per `docs/COMFYUI.md`.

### 15.2 Execution status

| Verification | Status |
| --- | --- |
| Module 4 backend tests executed | **Not run in this audit** |
| Module 4 frontend tests executed | **Not run in this audit** |
| TypeScript typecheck for Module 4 | **Not run in this audit** |
| Real ComfyUI generation | **Not verified**; project docs record no running ComfyUI/checkpoint |
| Browser end-to-end against live Django | **Not performed** |
| Load/concurrency test | **Not performed** |
| Security scan/penetration test | **Not performed** |
| Production deployment test | **Not performed** |
| Coverage measurement | **Not available** |

No test result is claimed. The presence of a test does not prove it passes or that it exercises the current code.

### 15.3 What the authored tests appear to cover

Backend:

- ComfyUI submit/poll/download flow and sanitization;
- timeout/deadline enforcement;
- unsafe output reference rejection;
- content type/size/dimension validation;
- workflow placeholder count;
- generation prompt precedence and journal-body exclusion;
- owner scoping and foreign ID handling;
- prompt/step/seed/size bounds;
- logging privacy and safe error bodies;
- storage/DB failure cleanup;
- upload format/size/pixel/animation validation;
- spoofed filename/MIME;
- list/detail/update/delete ownership;
- post-commit file deletion and shared-file protection;
- favorite persistence and validation;
- collection CRUD, duplicate names, counts, ownership;
- membership idempotency and multi-collection membership;
- deletion keeping media/files;
- route resolution.

Frontend:

- rendering and type distinction;
- gallery filters/search;
- multipart upload and local preview;
- generation payload shape and query-param hints;
- summary/journal pairing and prompt preview;
- consent and double-click guard;
- invalid advanced options;
- retry and configuration guidance;
- AI disclosure and provenance;
- favorites optimistic rollback;
- collection create/rename/delete/membership;
- collections load failure;
- timeline merge/filter/date/favorites/collection scope;
- partial media/journal failure;
- delete and prompt PATCH;
- image fallback and empty states.

### 15.4 Testing gaps

1. **No real ComfyUI integration test.** All client tests use fakes. The actual HTTP contract, model loading, GPU memory, generation time, and output metadata behaviour are unverified.
2. **No browser E2E.** Frontend tests mock `fetch`; they do not exercise Vite proxy, session cookies, CSRF, Django, SQLite, or file serving together.
3. **No CSRF integration test for Module 4.** CSRF is configured and the shared client attaches the token, but this audit did not execute an end-to-end CSRF check for a media mutation.
4. **No load/concurrency test.** The unbounded synchronous generation path is untested under concurrent users.
5. **No storage backend test** beyond Django's test filesystem.
6. **No fuzzing** of image parsers or ComfyUI responses.
7. **No accessibility audit** with a real browser/assistive technology.
8. **No test of production media delivery**, because it is not implemented.
9. **No test of EXIF/GPS preservation or export risk.**
10. **No test of case-variant collection race** or concurrent upload/delete file cleanup.

### 15.5 Suggested verification commands (not executed here)

For the team to run when state changes are permitted:

```bash
# Backend Module 4
python manage.py test apps.media_library -v 2

# Frontend Module 4
cd frontend
npm run test -- src/features/media-library
npm run typecheck

# Real ComfyUI smoke test
# Follow docs/COMFYUI.md, including the management-shell smoke test.
```

These commands can create a test database and temporary media files, which is why they were not run under this report's read-only constraint.

---

## 16. Environment, Configuration, and Deployment

### 16.1 Runtime stack observed

| Layer | Technology / version |
| --- | --- |
| Backend framework | Django 5.2.18 |
| API | Django REST Framework 3.18.3 |
| CORS | django-cors-headers 4.9.0 |
| Environment loading | python-dotenv 1.2.4 |
| Image processing | Pillow 12.3.0 |
| HTTP client | requests 2.34.2 |
| Database | SQLite (`db.sqlite3`) |
| Media storage | Local filesystem (`media/`) |
| Frontend | React 18.3, react-router-dom 6.28, Vite 5.4, TypeScript 5.6 |
| Frontend tests | Vitest 2.1, Testing Library |
| AI provider | Local ComfyUI over HTTP (default `127.0.0.1:8188`) |

`google-genai` and `groq` are declared dependencies for other modules; Module 4 does not import them.

### 16.2 Module 4 settings

| Setting | Default | Effect |
| --- | --- | --- |
| `MEDIA_URL` | `"media/"` | Serializer normalizes to a leading slash |
| `MEDIA_ROOT` | `BASE_DIR / "media"` | Local storage |
| `MEDIA_IMAGE_MAX_BYTES` | 10 MB | Upload size cap |
| `MEDIA_IMAGE_MAX_PIXELS` | 40,000,000 | Upload/generated pixel cap |
| `COMFYUI_BASE_URL` | `http://127.0.0.1:8188` | Local ComfyUI endpoint |
| `COMFYUI_WORKFLOW_PATH` | `apps/media_library/workflows/stable_diffusion_1_5_text_to_image.json` | API-format workflow |
| `COMFYUI_CHECKPOINT` | `""` | **Empty by default → generation returns 503** |
| `COMFYUI_TIMEOUT` | 180 s | Total generation deadline |
| `COMFYUI_REQUEST_TIMEOUT` | 15 s | Per-request timeout, bounded by total deadline |
| `MEDIA_GENERATION_MAX_PROMPT_LENGTH` | 1000 | Prompt cap |
| `MEDIA_GENERATION_ALLOWED_SIZES` | `512x512,512x768,768x512` | Size allowlist; first is default |
| `MEDIA_GENERATION_MIN_STEPS` | 1 | Step floor |
| `MEDIA_GENERATION_MAX_STEPS` | 30 | Step ceiling |
| `MEDIA_GENERATION_DEFAULT_STEPS` | 20 | Default steps |
| `REST_FRAMEWORK` | Session authentication + `IsAuthenticated` | No throttle/pagination config |
| `DEBUG` | true unless production | Enables unauthenticated `/media/` serving |
| `DJANGO_ENV` | `development` | Production toggles security defaults |

All Module 4 settings are environment-overridable except the code constants `POLL_INTERVAL_SECONDS=0.75` and `MAX_DOWNLOAD_BYTES=20 MB`.

### 16.3 Production-related settings

`config/settings.py` gates these defaults on `IS_PRODUCTION`:

- `SECRET_KEY` must be non-default and at least 50 chars in production.
- `DEBUG` cannot be true in production.
- `SESSION_COOKIE_SECURE` and `CSRF_COOKIE_SECURE` default to true.
- `SECURE_SSL_REDIRECT`, HSTS, HSTS subdomains, and HSTS preload default to true/appropriate values.
- `SECURE_CONTENT_TYPE_NOSNIFF = True`.
- `SECURE_REFERRER_POLICY = "same-origin"`.
- `SECURE_PROXY_SSL_HEADER` is set for a reverse proxy.

These are project-wide controls, not Module 4-specific. Their presence does not prove a production deployment is configured or tested.

### 16.4 Deployment gaps and unresolved decisions

The repository documentation explicitly lists unresolved decisions relevant to Module 4:

1. **Media storage:** local filesystem (dev) vs S3/object storage.
2. **Media access:** authenticated delivery, signed URLs, or private object storage; the current capability URL is not access control.
3. **Rate limiting:** add DRF throttling on generation and authentication endpoints.
4. **Async AI execution:** whether to move generation to Celery/background jobs.
5. **Pagination:** adopt DRF pagination and a page-size policy.
6. **Upload limits / error code:** confirm size caps and whether to use `400` or `413`.
7. **Production web server / reverse proxy** for `/media/` and static files.

Additional deployment observations from the code:

- SQLite is the only configured database; no production database configuration is present.
- No WSGI/ASGI server configuration, container, process manager, or CI/CD definition was inspected.
- No backup/restore or retention policy for `media/`.
- No malware scanning or upload quarantine.
- No per-user storage quota.
- No monitoring/alerting integration.
- ComfyUI is assumed to run on the same machine; no model provisioning is automated.
- The target GPU profile (RTX 3050 Ti, 4 GB VRAM) is documented as a baseline, not validated.

### 16.5 Deployment readiness verdict

| Dimension | Verdict |
| --- | --- |
| Local demo with no AI | Code path plausible; upload/gallery/collections/timeline implemented, but not manually exercised in this audit |
| Local demo with AI | Requires installing ComfyUI, a licensed checkpoint, setting `COMFYUI_CHECKPOINT`, starting ComfyUI, and running the documented smoke test |
| Multi-user deployment | Not ready: no throttling/queue/quota, unauthenticated media in `DEBUG`, unresolved production media delivery |
| Production | Not ready: storage, DB, media authorization, rate limiting, monitoring, and deployment configuration are unresolved |
| Security posture | Good authorization/validation fundamentals; high-severity availability/privacy gaps remain |

---

## 17. End-to-End Example

> This example is illustrative. IDs, timestamps, names, and prompts are placeholders, not data from a real account. It assumes a signed-in session and a same-origin development proxy. It also shows what changes when ComfyUI is not configured, which is the default state.

### 17.1 Scenario

A signed-in user opens `/app/media`. Their library already contains:

- original photo `#11`;
- AI illustration `#12`, linked to journal entry `#2` and summary `#3`;
- collection `#7` "Weekend trips" containing photo `#11`.

### 17.2 Page load

Browser requests (via the Vite proxy):

```http
GET /api/media/
GET /api/media/collections/
GET /api/journal/entries/?page=1&page_size=100
GET /api/summaries/
Cookie: sessionid=…; csrftoken=…
```

Server behaviour:

- Media queryset: `MediaFile.objects.filter(owner=request.user)` with `select_related("summary")` and `prefetch_related("journal_entries", "collections")`.
- Collections queryset: owner-filtered with `prefetch_related("items")`.
- Journal and summaries are served by their own owner-scoped modules.

The page displays:

- All media: 2
- Original photos: 1
- AI illustrations: 1
- Favorites: 0

### 17.3 Upload a photo

User selects `holiday.png` (2 MB).

Client:

- `validateUploadFile` accepts PNG and size.
- Shows a local preview with `URL.createObjectURL`.
- Builds `FormData` with `file`.

Request:

```http
POST /api/media/
Content-Type: multipart/form-data; boundary=…
X-CSRFToken: <token from csrftoken cookie>
Cookie: sessionid=…; csrftoken=…
```

Server:

1. `MediaFileListCreateView` parses multipart.
2. `validate_file`:
   - non-empty;
   - ≤ 10 MB;
   - Pillow opens and verifies;
   - format `PNG` → `.png`;
   - not animated;
   - pixels ≤ 40,000,000;
   - renames to `upload.png`.
3. `perform_create` forces:
   - `owner=request.user`
   - `media_type=original`
   - `status=succeeded`
4. Storage path:

```text
media/users/<owner_id>/2026/10/<uuid>.png
```

Response:

```json
{
  "id": 21,
  "file": "http://127.0.0.1:8000/media/users/<owner_id>/2026/10/<uuid>.png",
  "media_type": "original",
  "prompt": "",
  "status": "succeeded",
  "is_favorite": false,
  "journal_entry_id": null,
  "journal_entries": [],
  "summary_id": null,
  "collection_ids": [],
  "provider": "",
  "model": "",
  "created_at": "2026-10-27T10:00:00.000000Z",
  "updated_at": "2026-10-27T10:00:00.000000Z"
}
```

UI:

- Prepends card `#21`.
- Clears collection/favorites filters.
- Shows "Upload complete" and a "View uploaded image" action.
- The uploaded photo is **not** linked to journal entry `#2`.

Privacy note: if the source PNG contained GPS EXIF, it is still present in the stored file.

### 17.4 Generate an illustration from a journal memory

User selects journal entry `#2` "Rainy afternoon" (recap: "A quiet afternoon reading by the window."), reviews the built prompt, gives consent, and clicks Generate.

Client validation:

- journal exists in the loaded list;
- no summary selected;
- prompt is empty, so the journal title/recap will be used;
- steps/seed valid.

Request:

```http
POST /api/media/generate/
Content-Type: application/json
X-CSRFToken: <token>
Cookie: sessionid=…; csrftoken=…

{
  "journal_entry_id": 2,
  "width": 512,
  "height": 512
}
```

Server:

1. `GenerateImageSerializer` resolves entry `#2` with `user=request.user`.
2. Prompt precedence: no manual prompt, no summary → build from title + recap:

```text
Illustrate this journal memory titled "Rainy afternoon". A quiet afternoon reading by the window.
```

3. Prompt length ≤ 1000.
4. Size `(512, 512)` is allowed.
5. Steps default 20.
6. `ComfyUIClient.generate`:
   - loads the workflow;
   - substitutes checkpoint, prompt, random seed, 512, 512, 20;
   - `POST /prompt`;
   - polls `GET /history/{prompt_id}`;
   - downloads `GET /view?filename=…&subfolder=…&type=output`;
   - validates/sanitizes to PNG.
7. View stores:

```json
{
  "id": 22,
  "file": "http://127.0.0.1:8000/media/users/<owner_id>/2026/10/<uuid>.png",
  "media_type": "ai_generated",
  "prompt": "Illustrate this journal memory titled \"Rainy afternoon\". A quiet afternoon reading by the window.",
  "status": "succeeded",
  "is_favorite": false,
  "journal_entry_id": 2,
  "journal_entries": [{"id": 2, "title": "Rainy afternoon"}],
  "summary_id": null,
  "collection_ids": [],
  "provider": "comfyui",
  "model": "<configured checkpoint>",
  "created_at": "2026-10-27T10:05:00.000000Z",
  "updated_at": "2026-10-27T10:05:00.000000Z"
}
```

8. `journal_entry.photos.add(media)` creates the M2M link.

UI:

- Shows "AI-generated illustration" with disclosure.
- Shows the prompt, "Source: Rainy afternoon · Journal memory".
- Shows links to the journal and summary (if any).
- Offers favorite, details, and "Open source memory".
- "Open source memory" switches to Timeline and opens entry `#2` with the new artwork linked.

#### Default-configuration variant

If `COMFYUI_CHECKPOINT` is empty (the repository default), the workflow cannot be built. The server returns:

```http
HTTP/1.1 503 Service Unavailable
{"detail": "Image generation is not configured."}
```

No media row or file is created. The UI shows the "ComfyUI isn't configured" guidance and a retry button; retrying without changing configuration will fail the same way.

#### Timeout variant

If ComfyUI takes longer than 180 seconds:

```http
HTTP/1.1 504 Gateway Timeout
{"detail": "Image generation timed out. Try again."}
```

No row/file is created. The ComfyUI job may still be running. The UI suggests a smaller size or fewer steps and offers retry.

### 17.5 Favorite the new image

User taps the heart on result `#22`.

Request:

```http
PATCH /api/media/22/favorite/
Content-Type: application/json
X-CSRFToken: <token>

{"is_favorite": true}
```

Server:

- owner-scoped `get_object_or_404`;
- validates boolean;
- saves `is_favorite=True`;
- returns the full media representation.

UI:

- Optimistically shows filled heart immediately;
- reconciles with server response;
- on failure, rolls back and shows an error notice.

### 17.6 Add to a collection

User opens detail for `#22` and checks "Weekend trips" (`#7`).

Request:

```http
POST /api/media/collections/7/items/
Content-Type: application/json
X-CSRFToken: <token>

{"media_id": 22}
```

Server:

- verifies collection `#7` belongs to the user;
- verifies media `#22` belongs to the user;
- checks whether the join already exists;
- adds it if new, returns `201`; if already present, returns `200`;
- updates `collection.updated_at`.

UI:

- checkbox becomes checked;
- membership summary updates ("1 of 1");
- collection card item count increments.

### 17.7 Timeline view

User clicks Timeline. The page does not issue a new request. It merges:

- journal event `#2` at `2026-09-15T15:40:00Z`;
- media events `#11`, `#12`, `#22` at their `created_at` timestamps.

The journal event shows:

- title "Rainy afternoon";
- recap excerpt;
- summary chip (if loaded);
- linked media thumbnails `#12` and `#22` (after generation).

The media events show:

- type badge (original/AI);
- prompt/title;
- linked journal entry buttons;
- summary link when present;
- favorite button.

Filters:

- "Journal memories" shows only journal events.
- "Favorites only" shows only favorited media and hides journal-only events.
- Collection `#7` shows only media in that collection and journal events with linked media in it.
- Date range is applied to local calendar dates.

### 17.8 Delete the uploaded photo

User deletes `#11`.

Request:

```http
DELETE /api/media/11/
X-CSRFToken: <token>
```

Server:

1. Captures `file.name` and storage.
2. `transaction.atomic()`:
   - deletes the row (M2M join rows go with it);
3. `transaction.on_commit`:
   - if no other row references the stored name, deletes the file;
   - logs a warning if deletion fails.
4. Returns `204`.

UI:

- Removes `#11` from the gallery/timeline;
- decrements collection `#7` count;
- shows "Image #11 was deleted from your library."
- If `#11` was open in detail, closes it.

### 17.9 What this example demonstrates

- The server, not the client, owns provenance and type.
- Journal body text never leaves Django for generation.
- Generation failure does not leave partial rows/files.
- File cleanup is decoupled from the row transaction.
- Collections never cascade-delete media.
- The timeline is a read-time projection of existing owner-scoped data.

---

## 18. Architectural Assessment, Limitations, and Prioritized Recommendations

### 18.1 Strengths

1. **Clear module boundary.** `apps/media_library` owns media, collections, and ComfyUI integration. Journal and summary concerns stay in their modules; Module 4 reads them through owner-scoped queries.
2. **Backend-only AI.** No provider URL, workflow, key, or token reaches the browser. React never calls ComfyUI.
3. **Strong ownership discipline.** Every inspected media/collection/favorite/membership path filters by the authenticated user. Foreign IDs are not distinguishable from missing IDs.
4. **Server-authoritative mutation surface.** Uploads cannot set type/provenance; updates only change `prompt`; membership validates both sides.
5. **Layered image validation.** Upload and generated output each have format, size, animation, pixel, and decode checks. Generated output additionally has content-type, dimension, and metadata checks.
6. **Path-traversal and redirect hardening.** ComfyUI output references are constrained; downloads do not follow redirects; streamed bytes are capped.
7. **Privacy-aware prompt construction.** The journal body is excluded; prompt text is not logged; generated metadata is stripped.
8. **Robust failure cleanup.** Upload and generation failures remove committed files; deletion cleans up after commit; storage cleanup failures do not resurrect rows.
9. **Thoughtful UX.** Consent, no generation on load, double-click guard, AI disclosure, partial-failure handling, optimistic favorites with rollback, accessible labels/statuses.
10. **Feature completeness for a personal library.** Upload, gallery, search/filter/sort, favorites, multi-collection membership, detail editing, deletion, timeline, and local generation are all represented in code.

### 18.2 Limitations

#### Functional

- Real ComfyUI generation is unverified and unconfigured by default.
- Uploaded photos cannot be linked to journal entries/summaries through Module 4.
- Only one image per request and one fixed workflow.
- No image-to-image/inpainting/LoRA/multi-image support.
- No stored generation settings (seed/steps/size) or failure rows.
- No face recognition/People integration.
- `MediaCollection` is not in admin.

#### Operational

- Synchronous generation can occupy a worker for 180 seconds.
- No queue, no concurrency cap, no cancellation.
- No throttle on generation or upload.
- No per-user storage quota.
- No pagination for media/collections; timeline loads all journal pages.
- No monitoring/metrics/health checks.
- No production media delivery/authorization design.
- SQLite/local filesystem only.

#### Privacy/security

- Unauthenticated `/media/` in `DEBUG`.
- Original EXIF/GPS preserved.
- Prompt moderation absent.
- Admin can search prompts.
- Failed generation not auditable.
- Capability URLs may leak through logs/history/referrers.

#### Testing

- No real ComfyUI integration test.
- No browser E2E.
- No load/concurrency test.
- No executed Module 4 results in this audit.
- No production media/storage test.

#### Maintainability

- `MediaLibraryPage.tsx` is 1,292 lines with many responsibilities.
- Client constants duplicate server limits.
- The media page owns four independent data-loading lifecycles.
- The timeline/search logic is client-side and may become expensive.

### 18.3 Prioritized recommendations

#### P0 — before using Module 4 beyond a trusted local demo

1. **Verify real ComfyUI end-to-end.**
   - Install ComfyUI and a licensed SD 1.5 checkpoint.
   - Set `COMFYUI_CHECKPOINT` to the exact filename.
   - Run the smoke test in `docs/COMFYUI.md`.
   - Record actual generation time, VRAM behaviour, output dimensions, and metadata stripping.
   - Test all three allowed sizes and the 1–30 step range.
   - Acceptance: a real `201`, a stored PNG with no prompt/workflow metadata, and a successful re-open.

2. **Define and implement authenticated media delivery.**
   - Options: an authenticated Django view with owner checks; signed URLs with expiry; private object storage.
   - Remove or strictly limit the unauthenticated `DEBUG` route outside local development.
   - Acceptance: a request without the owner's authorization cannot read the file, even with the URL.

3. **Add generation/upload resource controls.**
   - DRF throttle for generation (per user and globally).
   - Concurrency cap or queue; return `429`/`503` with `Retry-After` when saturated.
   - Per-user upload quota and optional rate limit.
   - Acceptance: concurrent generation attempts cannot exhaust workers/GPU; disk usage is bounded.

#### P1 — before any multi-user or internet-facing deployment

4. **Move generation to a background job.**
   - Persist `pending`/`processing`/`succeeded`/`failed` rows.
   - Add cancellation/timeout handling and a job ID.
   - Add idempotency keys to prevent duplicate generation on retry.
   - Acceptance: HTTP returns quickly; job status is observable; timeout cancels or clearly abandons the job; retries are safe.

5. **Add pagination and server-side filtering.**
   - DRF pagination for media/collections.
   - Query parameters for type, favorites, collection, search, sort.
   - Timeline should page server-side or use a dedicated endpoint if libraries grow.
   - Acceptance: bounded response sizes; stable page navigation.

6. **Address upload metadata privacy.**
   - Strip EXIF/GPS/ICC on upload, or offer a clear opt-in/opt-out.
   - Document the decision and test it.
   - Acceptance: exported/shared uploads no longer leak location/device metadata by default.

7. **Add observability.**
   - Structured logs for generation outcome, duration, size/steps, error class (never prompt text).
   - Metrics for 502/503/504 rates, generation duration, queue depth, disk usage, orphan files.
   - Alerts for repeated failures and saturation.
   - Acceptance: operators can diagnose failures without reading user content.

8. **Expand verification.**
   - A real ComfyUI integration test in a controlled environment.
   - Browser E2E for login → upload → generate → favorite → collection → timeline → delete.
   - CSRF-enforced API test for Module 4 mutations.
   - Load test for concurrent generation and large libraries.
   - Acceptance: tests are executed in CI and results recorded.

#### P2 — quality and product completeness

9. **Consider upload-to-journal/summary linking** if users expect uploaded photos to appear inside journal memories. This requires a deliberate API and UI design plus ownership validation.
10. **Add prompt/content policy controls** appropriate to the product (blocklists, user reporting, model policy). Keep the current privacy boundary: do not send journal bodies.
11. **Normalize collection uniqueness in the database** (e.g., case-insensitive collation or a normalized name column) to close the concurrency gap.
12. **Register `MediaCollection` in admin** or explicitly document why it is omitted; add admin privacy guidance for prompt search.
13. **Split the media page** into smaller containers/hooks for maintainability; keep server limits in one shared source of truth if possible.
14. **Store generation settings** (seed/steps/size) if reproducibility is a product requirement.
15. **Document the capability-URL risk** in user-facing help if media sharing is ever enabled.

### 18.4 Architectural verdict

Module 4's backend design is sound for a local-first personal application: explicit ownership, server-owned provenance, layered validation, safe errors, and local-only AI. Its main architectural debt is not correctness of the happy path but **operational maturity**: media delivery, generation concurrency, quotas, pagination, observability, and real external-service verification. The code is beyond a prototype in authorization and validation rigor, but it is not yet a production service.

---

## 19. Glossary and Source Reference Index

### 19.1 Glossary

| Term | Meaning in this report |
| --- | --- |
| **MediaFile** | Django model for one uploaded or AI-generated image. |
| **MediaCollection** | User-owned grouping of media via a many-to-many relation. |
| **Owner scoping** | Filtering every query by the authenticated user so foreign objects are invisible. |
| **Capability URL** | A URL whose secrecy is the only access control; the media URL is one in `DEBUG`. |
| **CSRF** | Cross-Site Request Forgery protection; Django sets a token cookie and DRF requires it on unsafe session-authenticated requests. |
| **SessionAuthentication** | DRF authentication using Django's session cookie; enforces CSRF for unsafe methods. |
| **ComfyUI** | Local Stable Diffusion workflow server used by Module 4 for image generation. |
| **Checkpoint** | The Stable Diffusion model file name loaded by ComfyUI. |
| **API-format workflow** | ComfyUI's JSON graph format accepted by `POST /prompt`. |
| **Prompt precedence** | Manual prompt → summary `illustration_prompt` → journal title + recap. |
| **Provenance** | The stored links describing where media came from: owner, journal M2M, summary FK, provider, model. |
| **Recap** | `JournalEntry.summary_text`, used to build a journal-based prompt; distinct from the full body `text`. |
| **Sanitization** | Validating and re-encoding generated image bytes, clearing metadata, and returning a canonical PNG. |
| **EXIF/GPS** | Metadata embedded in photos; preserved in original uploads, stripped from generated output. |
| **Idempotency** | The property that repeating a request has the same effect as one request; generation does not have it. |
| **Throttling** | Rate limiting requests per user/IP; not implemented in Module 4. |
| **Synchronous generation** | The HTTP request blocks while ComfyUI runs and polls. |
| **SET_NULL** | Django delete behaviour that clears a foreign key instead of deleting the referencing row. |
| **M2M** | Many-to-many relation; used for journal↔media and collection↔media. |
| **Capability leak** | Exposure of a media URL through logs, history, referrers, or sharing. |
| **Test-authored** | Tests exist in the repository but were not executed during this audit. |
| **Unverified** | Cannot be confirmed from static code alone; requires running external services or a live system. |

### 19.2 Source reference index

#### Backend

| File | Role | Key locations |
| --- | --- | --- |
| `apps/media_library/models.py` | Media and collection models, upload path | `media_upload_path` 9-12; `MediaFile` 15-70; `MediaCollection` 73-111 |
| `apps/media_library/serializers.py` | Upload validation, safe URL, detail/update, generation resolution, collections | `SafeMediaImageField` 43-65; `validate_file` 128-168; `create` 170-190; `MediaFileDetailSerializer` 193-220; collection validation 227-296; `GenerateImageSerializer` 299-493 |
| `apps/media_library/views.py` | Owner-scoped views, generation orchestration | list/create 54-73; detail/delete 76-105; generate 108-204; favorite 207-221; collections 224-317 |
| `apps/media_library/comfyui.py` | ComfyUI HTTP client and sanitization | exceptions 44-71; path/reference checks 81-132; sanitize 135-198; client 201-547; workflow 279-328; submit 347-385; poll 387-451; download 456-541 |
| `apps/media_library/journal_context.py` | Owner-scoped journal lookup and private prompt builder | 17-49 |
| `apps/media_library/urls.py` | `/api/media/` routes | 20-44 |
| `apps/media_library/admin.py` | MediaFile admin registration | 1-11 |
| `apps/media_library/apps.py` | App config | 1-6 |
| `apps/media_library/workflows/stable_diffusion_1_5_text_to_image.json` | API-format SD 1.5 workflow | 1-60 |
| `apps/media_library/migrations/0001_initial.py` | Initial `MediaFile` | 19-37 |
| `apps/media_library/migrations/0002_mediafile_status.py` | Adds status | — |
| `apps/media_library/migrations/0003_mediafile_summary_provider_model.py` | Provenance fields; removes untrusted integer | 1-52 |
| `apps/media_library/migrations/0004_mediafile_is_favorite_mediacollection.py` | Favorites and collections | 1-38 |
| `apps/media_library/tests.py` | 155 backend tests | 1-2746 |
| `apps/journal/models.py` | `JournalEntry`, `photos` M2M | 5-31 |
| `apps/summaries/models.py` | `Summary`, `illustration_prompt`, journal FK | 57-100 |
| `config/settings.py` | Media/ComfyUI/auth/CSRF/CORS settings | media 323-378; DRF 392-399; CORS 406-418; session 425-430; CSRF 439-462; security 490-511 |
| `config/urls.py` | API mounts; DEBUG media serving | 112-126 |
| `config/views.py` | CSRF failure and error handlers | 28-35 |
| `requirements.txt` | Backend dependencies | 6-32 |

#### Frontend

| File | Role | Key locations |
| --- | --- | --- |
| `frontend/src/app/router.tsx` | `/app/media` route under `RequireAuth` | 61-79 |
| `frontend/src/layouts/AppLayout.tsx` | Navigation entry | 18, 27 |
| `frontend/src/services/apiClient.ts` | Fetch wrapper, credentials, CSRF | 1-106 |
| `frontend/src/services/media.ts` | Typed media API | 1-86 |
| `frontend/src/services/journal.ts` | Journal list-all pagination | 23-33 |
| `frontend/src/services/summaries.ts` | Summary list API | 27-35 |
| `frontend/src/features/media-library/pages/MediaLibraryPage.tsx` | Page orchestration | 1-1292 |
| `frontend/src/features/media-library/components/UploadForm.tsx` | Upload UI | 1-172 |
| `frontend/src/features/media-library/components/GenerateImageForm.tsx` | Generation UI | 1-755 |
| `frontend/src/features/media-library/components/MediaDetailDialog.tsx` | Detail, prompt edit, collections, delete | 1-285 |
| `frontend/src/features/media-library/components/MediaCard.tsx` | Gallery card | 1-111 |
| `frontend/src/features/media-library/components/MediaImage.tsx` | Image fallback | 1-61 |
| `frontend/src/features/media-library/components/CollectionsPanel.tsx` | Collections list | 1-156 |
| `frontend/src/features/media-library/components/CollectionMembership.tsx` | Membership checkboxes | 1-111 |
| `frontend/src/features/media-library/components/MemoryTimeline.tsx` | Timeline UI | 1-596 |
| `frontend/src/features/media-library/components/TimelineEventCard.tsx` | Timeline event cards | 1-258 |
| `frontend/src/features/media-library/components/TimelineMemoryDialog.tsx` | Journal memory dialog | 1-138 |
| `frontend/src/features/media-library/timelineHelpers.ts` | Merge/filter/group logic | 1-368 |
| `frontend/src/features/media-library/artHelpers.ts` | Prompt precedence, failure classification | 1-174 |
| `frontend/src/features/media-library/mediaHelpers.ts` | Mirrored limits, labels, examples | 1-62 |
| `frontend/src/types/media.ts` | TypeScript media shapes | 1-60 |
| `frontend/src/utils/env.ts` | `VITE_API_BASE_URL` | 1-9 |
| `frontend/src/services/csrf.ts` | Cookie reading | 1-25 |
| `frontend/vite.config.ts` | Dev proxy, port 3000 | 1-40 |
| `frontend/package.json` | Frontend versions/scripts | 1-39 |
| `frontend/src/features/media-library/pages/MediaLibraryPage.test.tsx` | 45 page tests | 1-1623 |
| `frontend/src/features/media-library/timelineHelpers.test.ts` | 15 helper tests | 1-338 |
| `frontend/src/features/media-library/artHelpers.test.ts` | 15 helper tests | 1-181 |
| `frontend/src/features/media-library/README.md` | Feature status and safeguards | 1-46 |

#### Documentation

| File | Role |
| --- | --- |
| `docs/API_CONTRACT.md` §3.5 | Media API contract, access-model warning, generation/failure/ownership notes |
| `docs/API_CONTRACT.md` §4 | Unresolved decisions: storage, rate limiting, pagination, media delivery, AI execution |
| `docs/COMFYUI.md` | ComfyUI architecture, configuration, verification status, smoke test, limitations |
| `frontend/src/features/media-library/README.md` | Module 4 front-end status and generation safeguards |

### 19.3 Final verification statement

- **Source code modified by this report:** none.
- **Configuration modified by this report:** none.
- **Database or migrations modified by this report:** none.
- **Dependencies installed/updated/removed by this report:** none.
- **Environment files modified or values exposed by this report:** none.
- **Module 4 tests executed by this report:** none.
- **Real ComfyUI execution verified by this report:** none.
- **Production deployment verified by this report:** none.

This report describes the implementation as found in the repository and distinguishes implemented code, authored tests, documented limitations, and unverified runtime behaviour. It should not be read as a certification that Module 4 is production-ready.
