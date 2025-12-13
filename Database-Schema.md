## Purpose
Structure of the Firestore database used in the app.

# Database Diagram for SmartScribe
![Screenshot](https://drive.google.com/uc?id=1_BtQYVfLmotYz4UEmtHSqbhWZd19W0Rn)

# Collections and Documents

## Purpose
This document describes each collection and the structure of its documents in the SmartScribe database.

---

## Users Table (users)
**Purpose:**  
This collection stores user information for account management and personalization within the SmartScribe application. Each document represents a single user's profile, enabling user-specific interactions and data retrieval.

- **Document ID**: This is the `user_id` generated automatically to represent this document.

- **user_id**: string (Primary Key)
- **display_name**: string
- **email**: string (Unique)
- **password_hash**: string
- **created_time**: timestamp

### Document Structure:
```json
{
  "user_id": "example_uid",
  "display_name": "example name",
  "email": "example@gmail.com",
  "password_hash": "hashed_password",
  "created_time": "timestamp"
}
```
## TranscribedNotes Table (transcript)
### Purpose:

This collection contains documents representing notes that users have transcribed using the SmartScribe application. It allows users to keep a digital record of their thoughts, ideas, or tasks related to sustainability efforts.

Document ID: This is the note_id generated automatically to represent this document.

- **note_id**: string (Primary Key)
- **user_id**: string (Foreign Key, references Users.user_id)
- **content**: text
- **created_time**: timestamp

### Document Structure:
```json
{
  "note_id": "unique_note_id",
  "user_id": "reference_to_users",
  "content": "Transcribed content goes here.",
  "created_time": "timestamp"
}
```
---

## Relationships
- **Users** have many **TranscribedNotes** (one-to-many).
- Each **TranscribedNote** belongs to one **User** (many-to-one).

# JSON Schemas:

## Users Table Schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "user_id": {
      "type": "string",
      "description": "Unique identifier for the user"
    },
    "display_name": {
      "type": "string",
      "description": "The name of the user"
    },
    "email": {
      "type": "string",
      "format": "email",
      "description": "The email address of the user"
    },
    "password_hash": {
      "type": "string",
      "description": "Hashed password for user authentication"
    },
    "created_time": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp when the user was created"
    }
  },
  "required": [
    "user_id",
    "display_name",
    "email",
    "password_hash",
    "created_time"
  ]
}
```
## TranscribedNotes Table Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "note_id": {
      "type": "string",
      "description": "Unique identifier for the transcribed note"
    },
    "user_id": {
      "type": "string",
      "description": "Reference to the user document"
    },
    "content": {
      "type": "string",
      "description": "The transcribed content of the note"
    },
    "created_time": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp when the note was created"
    }
  },
  "required": [
    "note_id",
    "user_id",
    "content",
    "created_time"
  ]
}
```