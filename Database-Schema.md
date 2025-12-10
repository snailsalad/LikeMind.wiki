## Purpose: 
The LikeMind Firestore database stores all persistent data required by the app, including:

* User accounts and profile metadata
* Friend relationships and friend requests
* Chat threads and individual messages
* NPS (Net Promoter Score) survey responses
* The structure is optimized for:
* Real-time updates into FlutterFlow UI via streams
* Simple, predictable document shapes
* Clear relationships between users, chats, and analytics data

## Database Diagram 
```
                           ┌───────────────┐
                           │   users       │
                           │ (collection)  │
                           └──────┬────────┘
                                  │
                                  │ 1..*
                                  │  (friendships, requests, chats, NPS)
        ┌─────────────────────────┼─────────────────────────┐
        │                         │                         │
        ▼                         ▼                         ▼
┌────────────────┐       ┌──────────────────┐       ┌───────────────────┐
│ friend_requests│       │      chats       │       │   nps_responses   │
│ (collection)   │       │  (collection)    │       │   (collection)    │
└──────┬─────────┘       └────────┬─────────┘       └────────┬──────────┘
       │                          │                          │
   fromUserRef ─────┐         users[] (array of             uid → users/{uid}
   toUserRef   ─────┘         user refs)                    (reference via id)
                                  │
                                  │ 1..*
                                  ▼
                         ┌───────────────────┐
                         │   messages        │
                         │ (subcollection of │
                         │   chats/{chatId}) │
                         └───────────────────┘
                               │
                         senderID → users/{uid}
```
Collections:
* users
* friend_requests
* chats
* chats/{chatId}/messages
* nps_responses

## Collections and Documents
### `users` Collection

**Purpose**: Stores core profile and account data for each user.

**Document ID**: uid (matches Firebase Auth UID).

**Key relationships**:

* Referenced by friend_requests.fromUserRef / toUserRef.
* Referenced in chats.users[], chats.lastMessageUser.
* Referenced by messages.senderID.
* Linked to nps_responses.uid.

### `friend_requests` Collection

**Purpose**: Represents pending and resolved friend requests between users.

**Document ID**: Auto-generated.

**Key relationships**:

* `fromUserRef` and `toUserRef` both reference documents in users.

### `chats` Collection

**Purpose**: Represents a chat thread (usually 1:1, but structure supports multi-user).

**Document ID**: Auto-generated.

**Key relationships**:

* users is an array of user document references (users/{uid}).
* lastMessageUser references the user who sent the last message.
* Has a messages subcollection.

#### chats/{chatId}/messages Subcollection

**Purpose**: Stores individual messages belonging to a specific chat.

**Document ID**: Auto-generated.

**Key relationships**:

* senderID corresponds to a user’s UID (users/{uid}).
* Belongs to its parent chat document chats/{chatId}.

### nps_responses Collection

**Purpose**: Stores NPS survey responses associated with users.

**Document ID**: Auto-generated.

**Key relationships**:

* uid links back to users/{uid}.

## Fields and Data Types
`users `Collection

Stores core user profile information:

* Field | Type | Description
* -- | -- | --
* `email` | string | User’s email (matches Auth email).
* `display_name` | string | Name shown in the app.
* `photo_url` | Image Path | Public URL to profile picture in Firebase Storage.
* `uid` | string | Firebase Auth UID; also document ID.
* `created_time` | DateTime| First account creation time.
* `FirstName` | string | User’s first name.
* `LastName` | string | User’s last name.
* `Birthday` | DateTime | Date of birth (format depends on implementation).
* `Interests` | list<string> | List of interest tags selected by user.
* `AboutMe` | string | Free-form bio/description.
* `School` | string | University name.
* `SchoolYear` | int | Class year (e.g., "Sophomore" or 2027).
* `phone_number` | string | Optional phone number.
* `Major` | string | Primary academic major (from majors JSON list).
* `FinishedOnboarding` | bool | Whether the onboarding flow is completed.
* `loginCount` | int | Number of times user has logged in.
* `blocked` | list<reference> | Users this user has blocked.
* `blockedBy` | list<reference> | Users who have blocked this user.
* `friends` | list<reference> | Friend UIDs/refs.
* `friendsWithUser` | list<reference> | Additional friend relationship info (app-specific).

`friend_requests` Collection

* Field | Type | Description
* -- | -- | --
* `fromUserRef` | reference | Reference to sending user (users/{uid}).
* `toUserRef` | reference | Reference to receiving user (users/{uid}).
* `status` | string | "pending", "accepted", or "declined".
* `createdAt` | timestamp | Request creation time.
* `respondedAt` | timestamp/null | Time of acceptance/decline; null while pending.

`chats` Collection

<html><body>
<!--StartFragment--><html><head></head><body>
Field | Type | Description
-- | -- | --
users | array<reference> | List of participating users (users/{uid}).
lastMessage | string | Optional: path or content summary of last message.
lastMessageUser | reference | Reference to user who sent the last message.
messages | (denormalized) | Sometimes used as preview; full messages live in subcollection.
lastMessageTime | timestamp | Timestamp of latest message in this chat.

</body></html><!--EndFragment-->
</body>
</html>

`chats/{chatId}/messages` Subcollection

<html><body>
<!--StartFragment--><html><head></head><body>
Field | Type | Description
-- | -- | --
senderID | string | UID of sending user (users/{uid}).
content | string | Text of the message.
timestamp | timestamp | When the message was sent (server time).

</body></html><!--EndFragment-->
</body>
</html>

`nps_responses` Collection

<html><body>
<!--StartFragment--><html><head></head><body>
Field | Type | Description
-- | -- | --
uid | string | UID of user responding (users/{uid}).
score | int | NPS score (typically 0–10).
created_time | timestamp | When the survey response was captured.

</body></html><!--EndFragment-->
</body>
</html>

## JSON Schema
305Soft standard JSON schema