# Purpose
This page provides detailed information about the web APIs and cloud functions used by the app. It includes descriptions of the API endpoints, request methods, request and response formats, and authentication mechanisms.

The Groq Whisper transcription API enables the app to transcribe audio files into text using Groq’s implementation of OpenAI’s Whisper model.

The Gemini AI Integration API allows the app to generate text-based responses using Google's Gemini 2.0 Flash model based on a provided prompt, mainly to summarize transcribed notes or to create useful summary notes.

## API Endpoints

### 1. Groq Whisper Transcription API

**Base URL:**  
`https://api.groq.com/openai/v1/audio`

**Endpoint:**  
`/transcriptions`

**Full Path:**  
`https://api.groq.com/openai/v1/audio/transcriptions`

**Request Method:**  
`POST`

**Purpose:**  
This endpoint transcribes audio files into text using Groq’s implementation of OpenAI’s Whisper model.

---

## Request Format

**Headers:**
- `Authorization: Bearer {groqKey}`  
  Example: `Bearer gsk_silgE6ksZk5SdWxt9EndWGdyb`

**Parameters:**
- `file`: A URL or binary file representing the audio to be transcribed.  
  Example: `https://firebasestorage.googleapis.com/...`
- `model`: A string specifying the transcription model (e.g., `whisper-1`).
- `response_format`: Format of the response. Common values include `json`, `text`, or `srt`.

---

## Response Format

Body:
The API returns a JSON object containing the transcription result. Example:

{
  "text": "Welcome to the Groq Whisper transcription demo."
}


## Authentication

This API requires a valid Groq API key passed in the `Authorization` header as a Bearer token.


## Request and Response Formats

### Request Headers
- `Authorization`: Bearer token with a valid Groq API key  
  Example: `Authorization: Bearer gsk_...`

### Request Parameters
- `file`: **Required.** Audio file to be transcribed.
- `model`: **Required.** Specifies the transcription model.
- `response_format`: **Optional.** Specifies the format of the returned transcription (`json`, `text`, `srt`, etc.).

### Response Body
Returns a JSON object with a `text` field containing the transcribed content.

{
  "text": "Transcribed audio content goes here."
}

---

### 2. Gemini AI Integration API

**Base URL:**  
`https://generativelanguage.googleapis.com/v1beta/models`

**Endpoint:**  
`/gemini-2-0-flash:generateContent` 

**Full Path:**  
`https://generativelanguage.googleapis.com/v1beta/models/gemini-2-0-flash:generateContent?key={api_key}`  

**Request Method:**  
`POST`  

**Purpose:**  
`This endpoint generates text-based responses using Google's Gemini 2.0 Flash model based on a provided prompt.`

---

## Request Format

**Headers:**  
`No custom headers are required beyond the API key in the URL query string.`
**Parameters:**  
- `api_key`: Your Google API key used for authentication.  
- `prompt`: A string containing the input prompt for the generative model.

**Request Body Example:**  

{
  "contents": [
    {
      "parts": [
        {
          "text": "Write a short poem about the ocean."
        }
      ]
    }
  ]
}

## Authentication (Gemini AI Integration API)

This API requires a valid Google API key passed as a query parameter in the request URL.  

**Method:**  
- Include the API key in the request URL using `?key={api_key}`.  

**Example Full Path:**  
`https://generativelanguage.googleapis.com/v1beta/models/gemini-2-0-flash:generateContent?key={api_key}`

**Notes:**  
- No additional headers are required beyond the API key in the URL.  
- The API key must be obtained from your Google Cloud project and kept secure.  

## Cloud Function - audioTranscribeUrl

**Base URL:**  
`https://<region>-<project-id>.cloudfunctions.net`  

**Endpoint:**  
`/audioTranscribeUrl`  

**Full Path:**  
`https://<region>-<project-id>.cloudfunctions.net/audioTranscribeUrl`  

**Request Method:**  
`POST` (Callable via Firebase Functions SDK)  

**Purpose:**  
This cloud function downloads an audio file from a provided URL and sends it to the Groq Whisper transcription API. It returns the transcribed text back to the client.

---

## Request Format

**Headers:**  
- Authorization: `Firebase Authentication` is required. The user must be logged in.  

**Parameters:**  
- `audioUrl`: A string representing the URL of the audio file to be transcribed.  

**Request Body Example:**  
{
  "`audioUrl`": "`https://firebasestorage.googleapis.com/...`"
}

---

## Response Format

**Body:**  
The API returns a JSON object containing the transcription result. Example:  
{
  "success": true,
  "text": "Welcome to the Groq Whisper transcription demo."
}

---

## Authentication

- Firebase Authentication is required.  
- The function checks `context.auth` to ensure the user is logged in.  
- The Groq API key must be configured as an environment variable (`GROQ_API_KEY`) on the server.  

---

## Request and Response Formats

**Request Headers:**  
- Firebase Authentication token (implicit via callable function).  
- Authorization header for Groq API: `Bearer {groqApiKey}`  

**Request Parameters:**  
- `audioUrl`: Required. A valid string URL pointing to the audio file.  

**Response Body:**  
Returns a JSON object with:  
- `success`: Boolean indicating if transcription succeeded.  
- `text`: The transcribed audio content.  

Example:  
{
  "success": true,
  "text": "Transcribed audio content goes here."
}
