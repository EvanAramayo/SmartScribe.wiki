# Architecture Documentation

## Purpose
This document outlines the architecture of the SmartScribe app, providing a detailed overview of both its frontend and backend components. It highlights the structure, major components, libraries, and tools used to ensure an efficient and seamless user experience. Additionally, it explains the interactions between these components.

### Architecture Diagram
The following illustration represents the architecture of the SmartScribe app, showing how the frontend and backend components interact.

**Architecture Diagram**
![Work in Progress](https://drive.google.com/uc?id=1N9m6Sf82mTrGdlCSBEtMK-ORHabe0Lxk)
---

### Frontend Architecture
The frontend of the SmartScribe app is developed using FlutterFlow, a visual development platform that simplifies the creation of user interfaces and app pages. This architecture is designed for modularity, scalability, and ease of collaboration among the development team.

#### Major Components
- **Pages**: Each page represents a distinct screen or view within the app, composed of various widgets and layouts that define user interaction and interface.

- **Widgets**: FlutterFlow provides a selection of core widgets for building the app’s interface. Key widgets include:
  - **Button Widget**: Used for actions like submitting forms or navigating between pages.
  - **TextField Widget**: Allows users to input text data such as login credentials or note content.
  - **ListView Widget**: Displays scrollable lists of items, ideal for showing user-generated notes or summaries.

- **UI Design**: The app's visual design is initially crafted in Figma, ensuring alignment with branding and user experience goals. Once approved, designs are implemented in FlutterFlow and linked to the app’s functionality.

#### Libraries and Tools
- **FlutterFlow**: The primary tool for frontend development, offering a drag-and-drop interface for creating pages and widgets.
- **Figma**: Used for designing and prototyping the UI prior to implementation in FlutterFlow.

### Interaction with Backend
The frontend communicates with the backend through API calls, sending and receiving data from Firebase services such as Firestore and Firebase Authentication. For instance, when a user logs in, the frontend engages with Firebase Authentication to authenticate credentials and log the user in.

---

### Backend Architecture
The backend of the SmartScribe app utilizes Firebase for essential functionalities like user authentication, data storage, and app analytics. The major Firebase tools employed in the backend include Firestore, Firebase Authentication, and Firebase Analytics.

#### Key Components
- **Firebase**: The core platform for backend services, managing user authentication, data storage, and analytics.
  
- **Firestore**: A NoSQL database that stores user data, app-related information, and notes created by users.

- **Firebase Analytics**: Provides insights into app usage and user behavior, helping track key performance metrics to enhance the user experience.

- **Firebase Authentication**: Manages user sign-ins, account creation, and identity verification.

### User Authentication and Account Creation
**Purpose**: To enable user login and account registration.

**Tools**: Firebase Authentication and Firestore.

- **Firebase Authentication**:
  - Verifies user identity and navigates them to the main app page upon successful login.
  - Supports methods such as Email and Password authentication.

- **Firestore**: 
  - Stores essential user information, including:
    - Email
    - Profile Photo
    - UID (User ID)
    - Account creation date/time
    - User Satisfaction Rating

  Other relevant data stored in Firestore includes:
  - User activities (e.g., recordings saved, notes generated).
  - Active user counts.
  - User retention metrics.
  - Completion rates for critical user flows (e.g., login, notes creation).

### Firebase Analytics
Firebase Analytics gathers data on user interactions, including:
- User activities (e.g., recordings made, pages accessed).
- Active users and retention rates.
- Completion rates for key tasks (e.g., note creation, summarization).
- Insights into the performance of specific features or buttons.

### Interaction with Frontend
The backend provides necessary data and authentication services to the frontend. For example, when a user creates an account, the frontend sends the credentials to Firestore, which securely stores the user’s profile information. Firebase Analytics tracks user behavior and interactions, delivering valuable insights to improve app functionality and user experience.

---

### Summary
The architecture of the SmartScribe app is designed for scalability, maintainability, and ease of development. The frontend, built with FlutterFlow, offers a modular and consistent user interface, while the backend, powered by Firebase, manages user authentication, data storage, and analytics. Together, these components create a seamless user experience and provide essential insights into app performance.