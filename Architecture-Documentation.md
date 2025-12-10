# Architecture Documentation

## Purpose: 
This document provides a comprehensive overview of the front and backend architecture used in the LikeMind app. It highlights the structure, major components, libraries, and tools used to ensure the app delivers a seamless and efficient user experience and how these features work together.

## Architecture Diagram. 
To Do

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

`friend_requests` Collection

Represents pending and resolved friend requests:
* `fromUserRef`
* `toUserRef`
* `status`
* `createdAt`
* `respondedAt`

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
