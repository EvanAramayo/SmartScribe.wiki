# Backend Services Documentation

## Purpose
This document details the configuration and usage of various backend services integrated into the SmartScribe app. These services include Authentication, Cloud Functions, Database Security, Metrics/Analytics, and Remote Configuration.

## Authentication

### Purpose
Configures and manages the authentication system for the app, including the methods used for user authentication and any custom rules or integrations.

### Authentication Usage
Authentication is used to verify user credentials during the login process and facilitate user account creation.

### Authentication Methods
- **Email/Password**: SmartScribe uses email/password-based authentication for user account creation and sign-in. This method allows users to register, log in, and manage their accounts securely.
- **Google Sign-In**: Users can also authenticate using their Google accounts for easier access.

### Custom Authentication Rules
There are no custom authentication rules specified beyond the standard Firebase Authentication methods.

## Cloud Functions

### Purpose
Overview of Cloud Functions used in SmartScribe, including their triggers, code, and deployment process.

### Cloud Function: audioTranscribeUrl
The `audioTranscribeUrl` Cloud Function downloads an audio file from a provided URL and sends it to the Groq Whisper transcription API. It returns the transcribed text back to the client.

### Cloud Function Code:
```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
const axios = require('axios');
const FormData = require('form-data');

{ cors: [/flutterflow.app$/, /flutterflow.io$/] }

// Initialize admin if not already done
if (!admin.apps.length) { 
  admin.initializeApp(); 
}

exports.audioTranscribeUrl = functions
  .region('us-central1')
  .runWith({
    timeoutSeconds: 300,
    memory: '1GB',
  })
  .https.onCall(async (data, context) => {
    // Security: require auth
    if (!context.auth) {
      throw new functions.https.HttpsError(
        'unauthenticated', 
        'User must be logged in to transcribe audio.'
      );
    }

    // Get audioUrl from data
    const audioUrl = data.audioUrl;
    if (!audioUrl || typeof audioUrl !== 'string') {
      throw new functions.https.HttpsError(
        'invalid-argument', 
        'audioUrl (string) is required.'
      );
    }

    // Get Groq API key from environment
    const groqApiKey = process.env.GROQ_API_KEY;
    if (!groqApiKey) {
      throw new functions.https.HttpsError(
        'failed-precondition', 
        'Groq API key is not configured on the server.'
      );
    }

    try {
      console.log('Downloading audio from:', audioUrl);

      // Download the audio file
      const audioFileResponse = await axios.get(audioUrl, {
        responseType: 'stream',
        timeout: 60000, // 60 second timeout
      });

      // Build multipart form data
      const formData = new FormData();
      formData.append('file', audioFileResponse.data, {
        filename: 'audio.mp3',
        contentType: 'audio/mpeg',
      });
      formData.append('model', 'whisper-large-v3-turbo');
      formData.append('response_format', 'json');

      const groqUrl = 'https://api.groq.com/openai/v1/audio/transcriptions';
      console.log('Sending audio to Groq...');

      // Send to Groq
      const response = await axios.post(groqUrl, formData, {
        headers: {
          ...formData.getHeaders(),
          'Authorization': `Bearer ${groqApiKey}`,
        },
        maxContentLength: Infinity,
        maxBodyLength: Infinity,
        timeout: 60000,
      });

      console.log('Groq response received:', response.status);

      // Return the transcription
      return {
        success: true,
        text: response.data.text || '',
      };
      
    } catch (err) {
      console.error('Error in audioTranscribeUrl:', 
        err?.response?.data || err.message);
      
      const errorMessage = err.response?.data 
        ? JSON.stringify(err.response.data)
        : err.message || 'Unknown error calling Groq API';
      
      throw new functions.https.HttpsError('internal', errorMessage);
    }
  }); 

```
## Database Security

### How/Where It Is Set
The database security rules are set by FlutterFlow and Firebase.

### Rules:
- **Write/read access**
- **Delete/create access**

## Metrics/Analytics
- **Metric 1 - Registration Rate**: Use Google Analytics.
  
- **Metric 2 - Net Promoter Score**: Use the in-app survey and collect responses as custom events in Google Analytics.
  
- **Metric 3 - Daily Active Users**: Measured in Firebase.
  
- **Metric 4 - Click Through Rate**: Use custom events to measure the rate of clicks through various user flows.
  
- **Metric 5 - Goal Completion Rate**: Set up a custom event for goal completion.
  
- **Metric 6 - Time from Last Login**: Measured in Firebase.

## Remote Configuration
There was no remote configuration used.




