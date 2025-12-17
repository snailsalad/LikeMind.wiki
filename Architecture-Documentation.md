# Architecture Documentation

## Purpose: 
This document provides a comprehensive overview of the front and backend architecture used in the LikeMind app. It highlights the structure, major components, libraries, and tools used to ensure the app delivers a seamless and efficient user experience and how these features work together.

## Architecture Diagram. 
```
                          ┌──────────────────────────────────────────────────┐
                          │                    FRONTEND                      │
                          │                (FlutterFlow App)                 │
                          └──────────────────────────────────────────────────┘
                                          │               ▲
                                          │               │
                                          ▼               │
                   ┌─────────────────────────────────────────────────────────┐
                   │                    UI LAYER (FlutterFlow)               │
                   │  - Pages (Login, Signup, Discovery, Profile, Chat)      │
                   │  - Components (Cards, Chat Bubbles, Profile Widgets)    │
                   │  - Navigation, Routing, Theming                         │
                   │  - State Mgmt: Local State, FFAppState, Stream Builder  │
                   └─────────────────────────────────────────────────────────┘
                                          │
                                          │ Actions: Firebase Calls,
                                          │ UI Events, API Requests
                                          ▼
          ┌────────────────────────────────────────────────────────────────────────┐
          │                 FRONTEND LOGIC (Generated Flutter/Dart)                │
          │   - API Requests (Majors/Hobbies JSON via Firebase Storage API)        │
          │   - Firebase Query Builders                                            │
          │   - Authentication Handlers                                            │
          │   - Real-Time Firestore Listeners                                      │
          └────────────────────────────────────────────────────────────────────────┘
                                          │
                                          │ HTTPS Requests, Auth Tokens, Streams
                                          ▼
       ┌────────────────────────────────────────────────────────────────────────────────┐
       │                                BACKEND (Firebase)                              │
       └────────────────────────────────────────────────────────────────────────────────┘
                                          │
             ┌───────────────────────────────────────────────────────────────────────┐
             │                         Firebase Authentication                       │
             │   - Email/Password Sign-Up/Login                                      │
             │   - Token refresh + session management                                │
             │   - Protects access to Firestore/Storage                              │
             └───────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
             ┌───────────────────────────────────────────────────────────────────────┐
             │                              Firestore                                │
             │   users Collection: Profile data, interests, school, friends, etc.    │
             │   friend_requests Collection: Pending/accepted requests               │
             │   chats Collection: Chat threads + subcollection of messages          │
             │   nps_responses Collection: NPS scores                                │
             │   Real-time listeners feed UI (Discovery, Chat, Friends)              │
             └───────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
             ┌───────────────────────────────────────────────────────────────────────┐
             │                             Firebase Storage                          │
             │   - Upload / retrieval of profile images                              │
             │   - Public JSON API for majors/hobbies                                │
             │       GET /majors.json                                                │
             │       GET /hobbies.json                                               │
             │   - Used during onboarding + profile creation                         │
             └───────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
             ┌───────────────────────────────────────────────────────────────────────┐
             │                           Firebase Analytics                          │
             │   - Tracks signup, login, onboarding                                  │
             │   - Discovery interactions                                            │
             │   - Matches viewed, messages sent                                     │
             │   - Friend request actions                                            │ 
             │   - App retention + engagement metrics                                │
             └───────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
             ┌───────────────────────────────────────────────────────────────────────┐
             │            Optional: Firebase Cloud Functions (Server Logic)          │
             │       - Auto-accept workflows                                         │
             │       - Push notifications on friend requests or chat messages        │
             │       - Cleanup routines                                              │
             │       - Future matchmaking/ML logic                                   │
             └───────────────────────────────────────────────────────────────────────┘


                                 ───────────────────────────────────
                                   SUMMARY OF DATA FLOWS
                                 ───────────────────────────────────

  FRONTEND → AUTH
        Email/Password → Token → Secured Firebase session

  FRONTEND → FIRESTORE
        - Read: user profiles, matches, friends, chats
        - Write: friend requests, messages, profile updates
        - Real-time updates stream directly into FlutterFlow UI

  FRONTEND → STORAGE
        - Upload profile images
        - Fetch majors.json + hobbies.json API

  FRONTEND → ANALYTICS
        - Automatically sends event logs (view, click, message_sent)

  FIRESTORE ↔ STREAM BUILDERS (FlutterFlow)
        - Real-time sync: messages, friend updates, profile edits

  OPTIONAL:
        Cloud Functions trigger on Firestore changes → send notifications
```

## Frontend Architecture. 
LikeMind app front-end is built primarily using FlutterFlow, a visual development platform that simplifies the creation of UI components and app pages. This architecture is designed for modularity, scalability, and ease of collaboration among the development team. Figma is used for designing and prototyping the UI before it is implemented in FlutterFlow.

### Technology Stack

* FlutterFlow – Primary no-code/low-code framework used to build all UI screens, flows, and interactions.
* Figma – Source of truth for UI/UX design, wireframes, and prototyping. All visual components are first created and validated here before being translated into FlutterFlow.
* Dart/Flutter (Generated Code) – Although we use FlutterFlow for development, the platform ultimately generates Flutter/Dart code. Developers may occasionally review generated code for debugging or performance considerations.

### Project Structure (FlutterFlow)

FlutterFlow organizes the project around:

* Pages – Each functional screen (Login, Signup, Discovery Feed, Profile, Chat, Friends List, Settings).
* Components – Reusable UI widgets such as match cards, chat bubbles, profile headers, and interest chips.
* Actions – Event-driven logic attached to UI elements (button presses, screen loads). Includes:
    * Firebase queries
    * Document creation/update operations
    * Navigation routes
    * Conditional logic
* Theme and Design Tokens – Shared global style tokens (colors, typography, spacing) synchronized with Figma.

### Design → Development Workflow (Figma → FlutterFlow)

1. UI/UX Prototyping in Figma

    * Screens are drafted with layout grids, spacing rules, and interactive annotations.
    * Color palettes and typography are defined as shared styles.

2. Design Tokens Export

    * Colors, icons, and styling guidelines replicated in FlutterFlow’s theme settings.

3. Component Mapping

    * Figma components (cards, buttons, chips) become FlutterFlow components.
    * Naming conventions preserved to maintain UI parity.

4. Page Assembly

    * Developers assemble UI in FlutterFlow using the approved components.
    * All interactions (queries, actions, API calls) added at this stage.

### State Management

FlutterFlow uses:

* Local State – Temporary variables for UI interactions (e.g., toggles, selection states).
* App State – Persistent data stored in FFAppState() (e.g., global user object, theme mode).
* Firestore Stream Builders – Real-time binding of Firestore documents to UI.

No custom provider/BLoC pattern is used unless manually added outside FlutterFlow’s editor.

## Backend Architecture.  
The backend of the LikeMind app leverages Firebase for key functionalities such as user authentication, data storage, and app analytics. Firebase tools used in the backend include Firestore (NoSQL database), Firebase Authentication, and Firebase Analytics.

### Technology Stack

* Firebase Firestore – Primary NoSQL database.
* Firebase Authentication – Account creation, login, session management.
* Firebase Storage – Stores user profile images and other media content.
* Firebase Analytics – Collects user interaction and event data to support product decisions.
* Cloud Functions (Optional / Planned) – Used for server-side automation such as friend-request handling or notification dispatch.

### Firestore Data Model (High Level)
`users `Collection

Stores core user profile information:
* `email`
* `display_name`
* `photo_url`
* `uid`
* `created_time`
* `FirstName`
* `LastName`
* `Birthday`
* `Interests`
* `AboutMe`
* `School`
* `SchoolYear`
* `phone_number`
* `Major`
* `FinishedOnboarding`
* `loginCount`
* `blocked`
* `blockedBy`
* `friends`
* `friendsWithUser`
* `pendingFriendRequest`

`friend_requests` Collection

Represents pending and resolved friend requests:
* `fromUserRef`
* `toUserRef`
* `status`
* `createdAt`
* `respondedAt`
-- Collection ultimately unused but included for posterity

`chats` Collection

Chat rooms or direct message threads:
* `users`
* `lastMessage`
* `lastMessageUser`
* `messages`
* `lastMessageTime`

`chats/{chatId}/messages` Subcollection

Transactional messages for each thread:
* `senderID`
* `content`
* `timestamp`

`nps_responses` Collection

Responses to net promoter score survey
* `uid`
* `score`
* `created_time`

### Firebase Authentication

* Email/password authentication.
* Integration with FlutterFlow’s built-in Auth Widgets.
* Guards routes that require user login.
* Tokens automatically refreshed by Firebase SDK (FlutterFlow handles this internally).

### Firebase Storage

Used for:

* User profile photos.
* Uploaded images (if implemented within chats or profiles).

FlutterFlow handles:

* File upload UI
* Storage path creation (e.g. /profilePhotos/{userId}.jpg)
* Automatic retrieval and caching

### Firebase Analytics

Used to track:

* User onboarding flow (signup, login)
* Discovery feed interactions (profile views, match clicks)
* Chat events (message sent, message received)
* Friend system interactions (sent/accepted friend requests)
* Engagement patterns (session durations, retention)

Analytics is integrated using:

* FlutterFlow event tracking
* Custom events added in action flows when necessary
