# UX Flow of Smartscribe
## Purpose
The purpose of the Technical Architecture section in developer documentation is to provide a comprehensive overview of the system's structure and technological components, ensuring a solid foundation for development and deployment. 

It helps developers understand the relationships between various system elements, including databases, servers, APIs, and third-party services. By outlining the architecture, including data flow, communication protocols, and integration points, this section ensures that developers can create a scalable, efficient, and maintainable system. 

It also serves as a crucial link between design and engineering teams, fostering collaboration by aligning technical constraints with the overarching project goals. By detailing the architectural choices and their rationale, the Technical Architecture section prepares developers to implement solutions that are robust, secure, and adaptable to future requirements, ultimately resulting in a high-quality product that meets both functional and performance standards.

## Wireframes
Displaying the layout of the different app screens within Smartscribe.
[![Screenshot 2025-12-13 135415](https://drive.google.com/uc?id=1aj2I0InGg59r_eikHdddc7wCfLpDHYry)](https://drive.google.com/file/d/1aj2I0InGg59r_eikHdddc7wCfLpDHYry/view?usp=drive_link)

## App Screens:
### Signup/Login Screen:
[![Screenshot 2025-12-13 131953](https://drive.google.com/uc?id=1SdTp1SHHxMJp-XPhKii6dbUQ2UorYj-i)](https://drive.google.com/file/d/1SdTp1SHHxMJp-XPhKii6dbUQ2UorYj-i/view?usp=sharing)

### Onboarding:
[![Screenshot 2025-12-13 132002](https://drive.google.com/uc?id=1YhUvwdU_UhYp4WwbDCCo3ADAQuxsav0t)](https://drive.google.com/file/d/1YhUvwdU_UhYp4WwbDCCo3ADAQuxsav0t/view?usp=drive_link)

### Audio Upload Screen:
[![Screenshot 2025-12-13 132019](https://drive.google.com/uc?id=1lIa1Wta3mOpPPOfMSpbaCSfA9NacvAEd)](https://drive.google.com/file/d/1lIa1Wta3mOpPPOfMSpbaCSfA9NacvAEd/view?usp=drive_link)

### Transcribed Notes Screen:
[![Screenshot 2025-12-13 132137](https://drive.google.com/uc?id=1h5crSaX9nYMF9us2EQQ1qbW2j4hLve3C)](https://drive.google.com/file/d/1h5crSaX9nYMF9us2EQQ1qbW2j4hLve3C/view?usp=drive_link)

### Summarized Notes:
[![Screenshot 2025-12-13 132121](https://drive.google.com/uc?id=183YUnN4t063d-v_FpfPpJ46cOl11dUid)](https://drive.google.com/file/d/183YUnN4t063d-v_FpfPpJ46cOl11dUid/view?usp=drive_link)

### NPS Rating Screen for User Reviews:
[![Screenshot 2025-12-13 132130](https://drive.google.com/uc?id=1ZUSaU6bAuOLKQTFk3JMGr0xJYyJqQHpG)](https://drive.google.com/file/d/1ZUSaU6bAuOLKQTFk3JMGr0xJYyJqQHpG/view?usp=drive_link)

### Transcription History:
[![Screenshot 2025-12-13 132114](https://drive.google.com/uc?id=1nXslecWbBDpBvvG5H5Lr0Hji9jkG7BSs)](https://drive.google.com/file/d/1nXslecWbBDpBvvG5H5Lr0Hji9jkG7BSs/view?usp=drive_link)

## SmartScribe App Screen Flow
### Overview

The app screen flow illustrates the navigation and interactions within the SmartScribe application, emphasizing functionalities related to audio transcription and AI-driven summarization. This flowchart will guide developers in understanding user pathways and designing intuitive screen transitions.

Flowchart Description:

Starting Point
User Authentication:
Users can either Sign Up or Log In to the app.
New users complete the sign-up process, while returning users access their accounts directly.

## Main Flow
### Onboarding Screen:

First-time users are greeted with a signup/login screen and then an onboarding screen 

### User Experience Survey:

A brief survey gathers feedback on user preferences and experience with the app.

### Audio Upload Screen:

Users can upload an audio file for transcription.
The screen allows for file selection from the device or cloud storage.

### Transcription Process:

After uploading, users are notified about the transcription status.
Once complete, the transcribed text is displayed in a clean and editable format.

### Summarization Feature:

Users can request a summary of the transcribed notes using Gemini AI.
The summarized notes are generated and presented for user review.

### Key Interactions: Users can upload audio file to get transcribed audio -> text notes and notes can be summarized.
[![Screenshot 2025-12-13 131903](https://drive.google.com/uc?id=1EOu1QT5Lr8a2qlHRb7y2BAMM6OIuVRmn)](https://drive.google.com/file/d/1EOu1QT5Lr8a2qlHRb7y2BAMM6OIuVRmn/view?usp=drive_link)