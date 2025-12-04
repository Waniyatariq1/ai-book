---
description: "Task list for Photo Album Organizer feature implementation"
---

# Tasks: Photo Album Organizer

**Input**: Design documents from `/specs/001-photo-album-organizer/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: All user stories include test tasks using Playwright, as specified in the implementation plan.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2)
- Include exact file paths in descriptions

## Path Conventions

- Paths assume a single web application structure as defined in `plan.md` (e.g., `src/`, `tests/`)

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create base project structure (Vite, `src/`, `public/`, `data/`, `tests/` directories) in the repository root
- [ ] T002 Initialize Vite project in the repository root
- [ ] T003 [P] Configure basic linting and formatting (e.g., Prettier, ESLint) for JavaScript and CSS

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T004 Setup local SQLite database connection and basic schema for `Photo` and `Album` entities in `src/services/database.js`
- [ ] T005 Implement photo metadata extraction logic (e.g., date from EXIF data if applicable, or file system metadata) in `src/utils/photoMetadata.js`
- [ ] T006 Configure Playwright for end-to-end testing setup, including browser launches and basic test configuration, in `tests/e2e/`

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Create and View Photo Albums (Priority: P1) 🎯 MVP

**Goal**: Enable users to import photos, see them grouped by date into albums, and view individual albums with a tiled photo display.

**Independent Test**: A user can upload photos, verify album creation/display on the main page, and successfully open an album to see its contained photos in a tiled layout.

### Tests for User Story 1 (using Playwright) ⚠️

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T007 [P] [US1] Write Playwright E2E test: Verify photo import and automatic date-based album creation in `tests/e2e/album_creation.spec.js`
- [ ] T008 [P] [US1] Write Playwright E2E test: Verify album listing on the main page and navigation to an album's detail view in `tests/e2e/album_navigation.spec.js`
- [ ] T009 [P] [US1] Write Playwright E2E test: Verify tile-like photo display within an album's detail view, ensuring all photos are rendered in `tests/e2e/album_view.spec.js`

### Implementation for User Story 1

- [ ] T010 [P] [US1] Create `Photo` and `Album` data models/schemas for SQLite database interaction in `src/services/database.js`
- [ ] T011 [US1] Implement photo import functionality, allowing users to select and process local image files, in `src/services/photoImporter.js` (depends on T010)
- [ ] T012 [US1] Integrate metadata extraction (T005) into the photo import process (T011) to automatically create new albums or add photos to existing date-based albums in `src/services/photoImporter.js`
- [ ] T013 [US1] Develop `AlbumListView` component, responsible for fetching and displaying the list of albums on the main page, in `src/views/AlbumListView.js`
- [ ] T014 [US1] Create `AlbumCard` component, used by `AlbumListView` to display individual album summaries (e.g., date, cover photo), in `src/components/AlbumCard.js` (depends on T013)
- [ ] T015 [US1] Develop `AlbumDetailView` component, responsible for displaying all photos within a selected album in a tiled layout, in `src/views/AlbumDetailView.js`
- [ ] T016 [US1] Create `PhotoTile` component, used by `AlbumDetailView` to render individual photo previews, in `src/components/PhotoTile.js` (depends on T015)
- [ ] T017 [US1] Implement basic client-side routing logic (e.g., using `HashRouter` or similar minimal approach) in `src/main.js` to navigate between `AlbumListView` and `AlbumDetailView`

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - Re-organize Albums (Priority: P2)

**Goal**: Enable users to re-order albums on the main page via drag-and-drop and persist this order across sessions.

**Independent Test**: A user can drag and drop an album to a new position on the main page, and verify that this new order is correctly saved and displayed after refreshing the application.

### Tests for User Story 2 (using Playwright) ⚠️

- [ ] T018 [P] [US2] Write Playwright E2E test: Verify drag-and-drop functionality for re-ordering albums on the main page (`AlbumListView`) in `tests/e2e/album_reordering.spec.js`
- [ ] T019 [P] [US2] Write Playwright E2E test: Verify the persistence of the user-defined album order after browser refresh or application restart in `tests/e2e/album_persistence.spec.js`

### Implementation for User Story 2

- [ ] T020 [US2] Enhance `AlbumListView` (`src/views/AlbumListView.js`) to incorporate drag-and-drop event listeners and visual feedback for re-ordering `AlbumCard` components
- [ ] T021 [US2] Implement logic within `src/services/database.js` to update and store the user-defined order of albums in the local SQLite database when albums are re-ordered
- [ ] T022 [US2] Modify `AlbumListView` (`src/views/AlbumListView.js`) to fetch and display albums according to the persisted user-defined order from the SQLite database

**Checkpoint**: All user stories should now be independently functional

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories or overall application quality.

- [ ] T023 Code cleanup, refactoring, and adherence to best practices across all implemented components and services
- [ ] T024 Performance optimization for image loading and rendering within `PhotoTile` components, considering large image sizes or numerous photos
- [ ] T025 Implement basic error handling and user feedback mechanisms for photo import failures, database errors, and UI interactions
- [ ] T026 Update `README.md` in the repository root with detailed setup instructions, usage guides, and information about the application's features

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - Depends on US1 for basic album display, but core drag-and-drop logic can be developed in parallel.

### Within Each User Story

- Tests (if included) MUST be written and FAIL before implementation
- Models before services
- Services before views/components
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks (T001-T003) can run in parallel
- Foundational tasks T004-T006 can run in parallel where independent (e.g., T005 and T006 are parallel to T004 setup)
- Within User Story 1, tasks T007-T009 (tests) can run in parallel. T010 (models) can run in parallel with tests. UI components (T013-T016) can be developed in parallel.
- Within User Story 2, tasks T018-T019 (tests) can run in parallel.
- Different user stories (US1, US2) can be worked on in parallel by different team members once the Foundational phase is complete.

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together:
Task: "Write Playwright E2E test: Verify photo import and automatic date-based album creation in tests/e2e/album_creation.spec.js"
Task: "Write Playwright E2E test: Verify album listing and navigation to album detail view in tests/e2e/album_navigation.spec.js"
Task: "Write Playwright E2E test: Verify tile-like photo display within an album in tests/e2e/album_view.spec.js"

# Launch UI components for User Story 1 together:
Task: "Develop AlbumListView component (main page displaying albums) in src/views/AlbumListView.js"
Task: "Create AlbumCard component for individual album display in src/components/AlbumCard.js"
Task: "Develop AlbumDetailView component (displaying photos within an album) in src/views/AlbumDetailView.js"
Task: "Create PhotoTile component for individual photo display within AlbumDetailView in src/components/PhotoTile.js"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies (unless explicitly stated)
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable (as much as possible)
- Verify tests fail before implementing
- Commit after each task or logical group of tasks
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence without strong justification.
