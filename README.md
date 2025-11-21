# conf-connect-app
ConfConnect is a mobile application developed to improve the conference experience for attendees by providing detailed information on presented articles, including titles, authors, descriptions, and schedules.

# ConfConnect

**ConfConnect** is a mobile application designed to enhance the conference experience for attendees by providing them with detailed information about the articles presented. The app follows a **Model-View-Controller (MVC)** architecture to separate concerns and promote an organised code structure.

## Features

### User Features
* **Article Listing & Details:** Users can view a list of articles and access detailed information such as the title, author, description, presentation time, and room location.
* **Community Chat:** A real-time chat feature allows attendees to discuss the conference, share opinions, and ask questions.
* **Q&A Section:** Users can submit questions regarding specific articles, which are subject to admin approval.
* **Location:** Displays the location where the conference is taking place via Google Maps integration.
* **Profile Management:** Users can view their information and manage their accounts.

### Admin Features
* **Dashboard:** A central hub for managing app content.
* **Manage Articles:** Admins can add, edit, and delete articles.
* **Manage Profiles:** Allows admins to check user accounts and review comments they have made.
* **Manage Questions:** Admins can approve or disapprove user questions submitted to the Q&A section.
* **Manage Location:** Admins can update the conference location displayed to users.

## Technology Stack

### Frontend
* **Kotlin:** Used for implementing business logic and managing UI interactions.
* **XML:** Utilized to design the user interface (UI), including layouts and views.

### Backend & Persistence
* **Firebase Realtime Database:** Used for storing and retrieving application data in real-time and syncing across devices.
* **Firebase Authentication:** Integrated for secure user authentication and management.

### Libraries
* **RecyclerView:** Efficiently displays large datasets in scrollable lists.
* **Glide:** Used for efficient image loading and caching.
* **Material Components:** Ensures consistent design across platforms.
* **Google Play Services Maps:** Integrated for location-based features.

## Demo Credentials

To evaluate the functionalities of ConfConnect, the following demo accounts are available:

**User Account**
* **Email:** `john.doe@example.com`
* **Password:** `JDoe@1234`

**Admin Account**
* **Email:** `admin@admin.com`
* **Password:** `admin1`

## Team Members
* António Santos
* Guilherme Marques
* Maria Luiza Salum
* Rafael Ribeiro
