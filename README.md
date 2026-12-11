<h1 align="center">Android Notes — Persistence & Notifications</h1>

<p align="center"><strong>A Kotlin note-taking application exploring relational persistence, paginated data retrieval, user authentication and background reminders.</strong></p>

<p align="center">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.2.21-7F52FF?logo=kotlin&amp;logoColor=white" />
  <img alt="Android" src="https://img.shields.io/badge/Android-API%2026%2B-3DDC84?logo=android&amp;logoColor=white" />
  <img alt="Compose" src="https://img.shields.io/badge/Jetpack%20Compose-UI-4285F4?logo=jetpackcompose&amp;logoColor=white" />
  <img alt="Room" src="https://img.shields.io/badge/Room-2.8.3-4169E1" />
  <img alt="Firebase Auth" src="https://img.shields.io/badge/Firebase-Authentication-DD2C00?logo=firebase&amp;logoColor=white" />
  <img alt="WorkManager" src="https://img.shields.io/badge/WorkManager-2.11.0-087E8B" />
</p>

## Overview

A UW–Madison CS 407 Android coursework project that combines a local relational notes database with Firebase Authentication, customizable preferences, paginated search and reminder-related infrastructure.

The application demonstrates how a mobile system can separate identity management, structured metadata, potentially large text payloads and asynchronous background processing. Firebase is used for authentication; note content is stored locally rather than synchronized to a cloud database.

## Feature inventory

| Capability | Current implementation |
| --- | --- |
| Authentication | Firebase email/password sign-in and account creation; local user mapping |
| Notes | Creation and deletion paths, editor UI, priority and reminder-date metadata |
| Local persistence | Room / SQLite database with three entities and transactional DAO methods |
| Large-note storage | File-backed content write path for text longer than 1,024 characters |
| Search | User-scoped title and inline-content matching; paginated results |
| Sorting | Five fields, each with ascending and descending order |
| Preferences | Per-user greeting and sort settings persisted with DataStore |
| Notifications | Reminder worker, time-ordered queue, priority channels and permission handling |
| Integration status | Existing-note loading, robust updates and end-to-end reminder scheduling need further wiring |

## System architecture

```mermaid
flowchart TD
    U["Jetpack Compose UI"] --> A["Firebase Auth"]
    A --> ID["Firebase UID to local User ID"]
    U --> V["ViewModels / UI state"]
    ID --> DB["Room / SQLite"]
    V --> DB
    DB --> P["PagingSource / Paging 3"]
    P --> U
    U --> KV["Preferences DataStore"]
    U --> E["Note save workflow"]
    E --> DB
    E --> F["App-private text files"]
    E -.-> W["Reminder queue / WorkManager"]
    W --> N["Android notification channels"]
```

The dashed connection denotes unfinished reminder scheduling integration. The worker and notification posting logic exist, but the inspected save flow does not register reminders with the queue or enqueue the worker.

## Engineering highlights

### 1. Relational database design

The Room schema separates user identity from note data using a junction table. This avoids duplicating user metadata across notes and supports user-scoped queries.

```mermaid
erDiagram
    USER ||--o{ USER_NOTE_RELATION : associates
    NOTE ||--o{ USER_NOTE_RELATION : associates
    USER {
        int userId PK
        string userUID UK
    }
    NOTE {
        int noteId PK
        string noteTitle
        string noteAbstract
        string noteDetail
        string notePath
        long lastEdited
        int priority
        long remindDate
    }
    USER_NOTE_RELATION {
        int userId PK, FK
        int noteId PK, FK
    }
```

- `User.userUID` has a unique index and maps a Firebase identity to a local numeric ID.
- `UserNoteRelation` uses a composite primary key and foreign keys with cascading deletion.
- Room type converters persist Java `Date` values as timestamps.
- DAO transactions group note insertion with user-note association, and group user-account deletion with deletion of associated notes.

The schema permits multiple user-note associations, although the current creation flow assigns a note to one user. The account-deletion routine deletes associated note records themselves, so it is not a safe shared-note ownership implementation without additional rules.

**Source:** [NoteDatabase.kt](app/src/main/java/com/cs407/noteapp_v2/data/NoteDatabase.kt)

### 2. Hybrid database and file-system persistence

The note save workflow uses a size threshold to decide where the full text is stored. Short notes remain in SQLite, while longer notes are written into the application's private files directory and referenced by path.

```mermaid
flowchart LR
    A["Save note"] --> B["Extract 20-character abstract"]
    B --> C{"Detail > 1,024 characters?"}
    C -->|No| D["Store text inline in Room"]
    C -->|Yes| E["Insert / upsert note metadata"]
    E --> F["Write app-private text file"]
    F --> G["Update note with file path"]
    D --> H["Return to note list"]
    G --> H
```

Writes run on `Dispatchers.IO`. The note row includes title, preview text, modification time, priority and optional reminder date regardless of which storage path is selected.

This design illustrates the separation of structured metadata from larger content payloads. The threshold is measured in Kotlin string length, not bytes. The current file-backed path is a write implementation; reading saved content into the editor and cleaning up superseded files are not yet implemented.

**Source:** [NoteContentPage.kt](app/src/main/java/com/cs407/noteapp_v2/ui/NoteContentPage.kt)

### 3. Paginated retrieval and dynamic SQL sorting

Room exposes a `PagingSource<Int, NoteSummary>` that joins the user, association and note tables. Search matches the title or inline detail using SQL `LIKE`, while parameterized `CASE WHEN` expressions select the sort field and direction.

```mermaid
flowchart LR
    A["Search query"] --> D["Parameterized Room query"]
    B["Saved sort preference"] --> D
    C["Local user ID"] --> D
    D --> E["PagingSource"]
    E --> F["Pager"]
    F --> G["Lazy paging items"]
    G --> H["Compose note list"]
```

| Paging / search setting | Value |
| --- | ---: |
| Configured page size | 20 |
| Prefetch distance | 10 |
| Search suggestion query limit | 10 |
| Available sort choices | 10 |
| Conditional development seed | 1,000 notes |

The five sort fields are note ID, title, last-edited timestamp, priority and reminder date. Each supports both directions. The development seed populates 1,000 example notes for an empty local user whose display name is `large`; it is a test-data generation mechanism, not a measured performance benchmark.

The current search query does not read file-backed note bodies, because these have a null inline detail field.

**Source:** [NotePage.kt](app/src/main/java/com/cs407/noteapp_v2/ui/NotePage.kt), [NoteDatabase.kt](app/src/main/java/com/cs407/noteapp_v2/data/NoteDatabase.kt)

### 4. Identity and per-user preferences

Firebase Authentication provides account creation and email/password sign-in. After successful authentication and display-name setup, the app looks up or inserts a local Room user identified by the Firebase UID.

Navigation is driven by the active `UserState`. A signed-in user is directed to the note list, while clearing authentication returns the application to the login screen.

The Preferences DataStore implementation uses the Firebase UID as a key. Each user's greeting and sorting preferences are serialized as JSON using Kotlin serialization and exposed through a Flow, allowing the Compose interface to react to preference changes.

**Source:** [LoginPage.kt](app/src/main/java/com/cs407/noteapp_v2/ui/LoginPage.kt), [ViewModels.kt](app/src/main/java/com/cs407/noteapp_v2/data/ViewModels.kt), [PreferenceKV.kt](app/src/main/java/com/cs407/noteapp_v2/data/PreferenceKV.kt), [NavPages.kt](app/src/main/java/com/cs407/noteapp_v2/NavPages.kt)

### 5. Background reminder infrastructure

The note editor supports selecting a reminder date, time and priority. Reminder metadata is persisted with the note.

The separate `ReminderWorker` extends WorkManager's `CoroutineWorker`. Its in-memory `TreeMap` is ordered by reminder time and then note ID. A coroutine `Mutex` protects individual queue operations. The upsert helper removes an existing entry for the same note ID before inserting its new reminder.

```mermaid
flowchart TD
    A["Note reminder date and priority"] -.-> B["Queue upsert"]
    B --> C["TreeMap ordered by time and note ID"]
    C --> D["CoroutineWorker polling loop"]
    D --> E{"Earliest reminder due?"}
    E -->|No| F["Delay 1 second"]
    F --> D
    E -->|Yes| G["Select notification channel"]
    G --> H{"Notifications enabled?"}
    H -->|Yes| I["Post notification"]
    H -->|No| J["Skip posting"]
    I --> K["Remove queue entry"]
    J --> K
    K --> F
```

The worker defines three Android notification channels and uses the note's priority to select an importance level:

| Note priority | Notification importance |
| --- | --- |
| Low | Low |
| Medium | Default |
| High | High |
| Unspecified | Default |

On Android 13 and later, the main activity requests notification permission. The worker checks whether notifications are enabled before posting.

**Integration limitation:** the current application does not enqueue this worker or populate its queue from saved notes. The queue is process-local, so it cannot survive process termination by itself. Its indefinite polling loop also needs a bounded, persistent scheduling design to support dependable reminders. These components demonstrate reminder processing logic, not guaranteed reminder delivery.

**Source:** [ReminderWorker.kt](app/src/main/java/com/cs407/noteapp_v2/data/ReminderWorker.kt), [MainActivity.kt](app/src/main/java/com/cs407/noteapp_v2/MainActivity.kt)

## Technology stack

| Layer | Technology |
| --- | --- |
| Language | Kotlin 2.2.21, JVM toolchain 21 |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Authentication | Firebase Authentication |
| Relational persistence | Room 2.8.3, SQLite, KSP |
| Pagination | AndroidX Paging 3.3.6 |
| Preferences | DataStore 1.1.7, Kotlin serialization |
| Background work | WorkManager 2.11.0, CoroutineWorker |
| Concurrency | Coroutines, Flow, StateFlow, Mutex |
| Build | Gradle 8.14.3, Android Gradle Plugin 8.13.0 |
| Android | Minimum API 26; compile and target API 36 |

## Repository structure

```text
Android-Notes-App-Persistence-Notifications/
├── app/src/main/
│   ├── java/com/cs407/noteapp_v2/
│   │   ├── MainActivity.kt         App entry and notification permission
│   │   ├── NavPages.kt             Auth-driven navigation
│   │   ├── data/
│   │   │   ├── NoteDatabase.kt     Room entities, DAOs and transactions
│   │   │   ├── PreferenceKV.kt     Per-user DataStore preferences
│   │   │   ├── ReminderWorker.kt   Queue and notification processing
│   │   │   └── ViewModels.kt       User and note-list state
│   │   └── ui/
│   │       ├── LoginPage.kt        Firebase sign-in and account setup
│   │       ├── NotePage.kt         Search, sorting and paginated list
│   │       ├── NoteContentPage.kt  Editor and note persistence
│   │       └── theme/              Compose styling
│   ├── res/                        Android resources
│   └── AndroidManifest.xml
├── app/build.gradle.kts            App dependencies and build configuration
├── gradle/                         Gradle wrapper and version catalog
└── README.md
```

## Run locally

### Requirements

- Android Studio with Android SDK 36.
- JDK 21 available for the project's configured toolchain and a compatible Gradle runtime.
- Android device or emulator running API 26 or later.
- An authorized Firebase development project with Email/Password Authentication enabled.

```bash
git clone https://github.com/sagoyal22/Android-Notes-App-Persistence-Notifications.git
cd Android-Notes-App-Persistence-Notifications
```

Register an Android app with application ID `com.cs407.noteapp_v2` in your Firebase development project and supply its `google-services.json` in `app/`. Use your own authorized environment rather than relying on the existing project's configuration. Never include privileged service-account credentials in a mobile application.

```bash
./gradlew assembleDebug
```

On Windows, use `gradlew.bat assembleDebug`. You can also open the project in Android Studio, sync dependencies and run it on your selected device.

## Current limitations and future work

- The editor currently initializes title and body as empty state even when an existing note ID is supplied; loading saved Room and file-backed content needs implementation.
- The upsert transaction assumes its returned row ID can always be resolved to a note ID. The update path needs explicit handling and tests, including the second upsert for file-backed notes.
- Database metadata and file writes are not atomic together; replacing or deleting notes does not currently remove old text files.
- File-backed note content is not included in SQL body search.
- Reminder queue helpers and notification posting exist, but reminder scheduling is not wired to the save/delete workflow. Durable scheduling should reconstruct reminders from persisted data and handle rescheduling, cancellation and notification permissions.
- Some reactive query collection and authentication handling could benefit from lifecycle and cancellation improvements.
- The repository contains example test scaffolding. This documentation is based on source inspection, not an executed build, device test or performance benchmark.

## Skills demonstrated

Relational database design · SQL joins and transactions · Local persistence · Paginated data access · Android authentication · Background-work infrastructure · Concurrent data structures · Kotlin and Jetpack Compose

Developed by [Saniya Goyal](https://github.com/sagoyal22) as a CS 407 coursework project.
