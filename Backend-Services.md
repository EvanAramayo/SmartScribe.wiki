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




