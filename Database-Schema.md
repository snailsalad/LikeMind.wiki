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
Description of each collection and the structure of its documents.

## Fields and Data Types
Details of the fields within each document, including data types and any relationships between collections.

## JSON Schema
305Soft standard JSON schema