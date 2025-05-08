Welcome to the Put U On wiki!

Cyra Uthoff, Emily Bardsley, Marcus Diaz, Michael Nester, Omar Dovesi

## Table of Contents

# A. Overview

**Project Name:**  
Put U On 

**Purpose:**
Provide a high-level overview of the project, including its goals and objectives.  
Put U On aims to help users discover new music and break out of their usual listening patterns by offering personalized song recommendations based on mood, weather, and suggestions from real people.

**Brief Description:**  
Put U On is a music discovery app designed to solve common challenges listeners face when trying to find fresh, meaningful music. The app curates track recommendations using multiple algorithms, taking the current weather into context for mood engagement, and allows friends to share music suggestions. It targets younger audiences interested in exploring new genres and connecting through music.

**Main Features:** Put U On features multiple interesting music recommendation algorithms, as well as ways to share those tracks with your friends and the world.

**Technologies Used:** Dart/Flutter, FlutterFlow, Firestore, Firebase, Figma

## B. Architecture

### Purpose:
This section details the technical structure and components of the *Put U On* application, including both frontend and backend architecture.

---

### Frontend Architecture

The frontend is developed using **FlutterFlow**,

- **Sign Up/Login Screen:** Handles account creation and login via email and password.
- **Onboarding Screen:** Users input their username, name, and general location. There's also a "Connect Spotify" button (current status: implementation or placeholder to be confirmed).
- **Recommendation Screen:** Displays personalized album recommendations, with actions to like, skip, or share songs.
- **Algorithm Selection Modal:** Allows users to choose between different recommendation styles, such as:
  - **Standard Flavor:** Uses genre preferences for traditional recommendations.
  - **Weather AI Flavor:** Incorporates real-time weather data and mood context for suggestions.
- **Liked Songs Screen:** Lists the songs the user has liked, with the most recent tracks at the top. These saved tracks can be removed, opened in Spotify, or shared as a 'recommendation'.
- **Recommendations/Social Screen:** This screen allows you to see tracks recommended by others. Two sorts are available: seeing recommendations from all users, or from those you follow as 'friends'. These tracks can be opened on Spotify.
  - **Friends List:** This subpage of the Recommendations Screen allows users to see their currently followed users and add/remove them.

---

### Backend Architecture

The backend includes the following components:

- **User Authentication:** Managed using **Firebase Authentication**, allowing secure login via email/password.
- **Database:** Likely handled by **Firebase Firestore**, which stores user data such as profiles, genre preferences, and listening history.
- **Weather Data:** Sourced from the **OpenWeatherMap API**, which provides real-time weather information based on user location.
- **Music Recommendations:** 
  - The app intends to eventually incorporate Spotify’s API for music metadata and playback control, but current integration is pending.

---

# C. UX Flow

**Purpose:** Describe the user experience flow, including the navigation and interaction within the app.

## Wireframes  
Visual sketches of each app screen.
Description of each collection and the structure of its documents.
<img width="1440" alt="Screen Shot 2025-04-07 at 10 54 56 AM" src="https://github.com/user-attachments/assets/3c22799f-cb75-4c4e-a5b3-a42bbbebe4d9" />
<img width="1440" alt="Screen Shot 2025-04-07 at 10 48 30 AM" src="https://github.com/user-attachments/assets/51a91aff-618c-4cb4-b9a0-f5ddb6cf9eb2" />



## App Screen Flow  (subject to change)
Flowchart showing the sequence of user interactions and transitions between screens.
Details of the fields within each document, including data types and any relationships between collections.

![Screen Shot 2025-05-04 at 4 36 40 PM](https://github.com/user-attachments/assets/16ac3895-0186-4097-b687-ddc7e60c0e8b)
![Screen Shot 2025-05-04 at 4 38 01 PM](https://github.com/user-attachments/assets/a88f2740-bda8-4919-9a8e-05312c5d82be)

### D. Database Schema

**Purpose:** Detail the structure of the Firestore database used in the app.

The Firestore database stores structured user and music data. The `users` collection holds individual user profiles, while the `liked_songs` collection tracks songs rated by users. Relationships are maintained using document references, such as linking each liked song to a specific user.

---

#### users Collection

| Field Name     | Data Type         |
|----------------|------------------|
| email          | String           |
| display_name   | String           |
| photo_url      | Image Path       |
| uid            | String           |
| created_time   | DateTime         |
| phone_number   | String           |
| location       | String           |
| user_name      | String           |
| reccomendation | Integer          |
| NPS            | Double           |
| login_count    | Integer          |
| manual_tags    | List\<String\>   |
|last_used_flavor| String           |
|dynamic_weights | String           |
| followers | List\<Doc Reference (users)\>|

---

#### liked_songs Collection

| Field Name   | Data Type              |
|--------------|------------------------|
| song_title   | String                 |
| artist       | String                 |
| rating       | Integer                |
| user         | Doc Reference (users)  |
| cover_art | Image Path |
|url| String|
|explicit|Boolean|
|added|DateTime|
|recommended|Boolean|


Each document in `liked_songs` is associated with a user and includes metadata such as song title, artist, and a numeric rating.

## Database Diagram  
Visual representation of the collections and documents.

<img width="1001" alt="image" src="https://github.com/user-attachments/assets/53cbbcd3-d8d2-4e8a-a4e8-5ea8ac705512" />

## JSON Schema  
305Soft standard JSON schema

# E. Metrics
- **Metrics Description:**
<img width="653" alt="Screen Shot 2025-04-03 at 10 16 23 AM" src="https://github.com/user-attachments/assets/7c28addf-62c8-4f5a-9179-7060df9d7fef" />

- **Metrics Collection:** 
## Metrics (HEART Framework)

### Happiness
- **Metric Name:** Net Promoter Score (NPS)
- **How to Collect:**  
  Prompt users within the app to optionally rate their experience on a scale of 0–10.  
  - Scores 0–6 = Negative  
  - Scores 7–10 = Positive

### Engagement
- **Metric Name:** Daily Active Users (DAU)
- **How to Collect:**  
  Use built-in active user tracking provided by Google Analytics for Firebase.

### Adoption
- **Metric Name:** Adoption Rate
- **How to Collect:**  
  Track the "New Users" metric in Firebase to monitor how many first-time users open the app.

### Retention
- **Metric Name:** Retention (R)
- **How to Collect:**  
  Measure how many users:  
  - Use the app consistently throughout a month  
  - Return to the app after their first use  
  - Like songs  
  - Engage with notifications

### Task Success
- **Metric Name:** Click-Through Rate (CTR)
- **How to Collect:**  
  Track the user flow across the following stages:  
  - Account creation  
  - Connecting Spotify account  
  - Receiving recommendations  
  - Saving recommendations  
  - Performing additional actions within the app


# F. API Documentation

**Purpose:** Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats.

## API Endpoints  
List of API endpoints with descriptions of their purpose.

### 1. [OpenWeatherMap API](https://api.openweathermap.org/data/2.5/weather?appid=1e86bed9ee2097338fe27b9cadb604f4&units=imperial)
- **Purpose:** Retrieves current weather data.
- **Method:** `GET`
- **Query Parameters:**
  - `appid`: API key for authentication
  - `units`: Measurement units (Fahrenheit)

---

### 2. [Callback API](https://callback-nqeqw2nsyq-uc.a.run.app)
- **Purpose:** Handles OAuth callback or other asynchronous server-side events.
- **Method:** `POST` 

---

### 3. [Spotify Callback API](https://spotifycallback-nqeqw2nsyq-uc.a.run.app)
- **Purpose:** Endpoint used to handle Spotify OAuth login callback.
- **Method:** `GET`

---

### 4. [Spotify User Profile API](https://api.spotify.com/v1/me)
- **Purpose:** Retrieves the authenticated Spotify user's profile information.
- **Method:** `GET`
- **Authentication:** Requires Bearer Token (OAuth 2.0)

## Request and Response Formats  

#### Example JSON Response (OpenWeatherMap API)

```json
{
  "coord": { "lon": -71.4128, "lat": 41.824 },
  "weather": [
    { "id": 801, "main": "Clouds", "description": "few clouds", "icon": "02d" }
  ],
  "base": "stations",
  "main": {
    "temp": 45.09,
    "feels_like": 41.97,
    "temp_min": 42.66,
    "temp_max": 47.16,
    "pressure": 1029,
    "humidity": 39,
    "sea_level": 1029,
    "grnd_level": 1022
  },
  "visibility": 10000,
  "wind": { "speed": 5.75, "deg": 70 },
  "clouds": { "all": 20 },
  "dt": 1744295006,
  "sys": {
    "type": 1,
    "id": 5441,
    "country": "US",
    "sunrise": 1744279974,
    "sunset": 1744327226
  },
  "timezone": -14400,
  "id": 5224151,
  "name": "Providence",
  "cod": 200
}
```

## G. Backend Services

**Purpose:**  
Detail the configuration and usage of various services integrated into the app.

A Firebase project was configured using the **Blaze Plan**, which provides scalable backend capabilities for production. The backend integrates multiple Firebase services to ensure secure, efficient, and dynamic app operations:

- **Email Authentication**: Enables secure sign-up and login using email and password.
- **Firestore & Storage Rules**: Manages user data and enforces access controls to ensure users can only access their own content.
- **User Collections**: Stores user-related information such as profile data and preferences.
- **Metrics and Analytics**: Uses Firebase Analytics to track user activity, retention, and key events within the app.
- **Remote Configuration and A/B Testing**: Allows dynamic adjustment of app parameters and controlled experimentation to optimize user experience (e.g., testing background color on the login/signup page).

These backend services work together to provide a secure, flexible, and user-focused app experience.

## Authentication

The application uses **email and password authentication** to verify user identities and manage secure access to app features. This method ensures a straightforward and reliable login process for users.

---

### Authentication Method Used

- **Email/Password Authentication**
  - **Purpose**: Allows users to register and log in using their email address and a secure password.
  - **Flow**:
    1. User registers with a valid email and password.
    2. Credentials are securely stored using encryption (e.g., hashed passwords).
    3. Upon login, the email and password are verified, and a session or token is created.

---

### Security and Configuration

- **Password Storage**: Passwords are securely hashed before being stored in the database.
- **Login Validation**: Input is validated to prevent injection attacks and enforce password policies.
- **Session Management**:
  - Upon successful login, a session or token is issued to authenticate further requests.
  - Sessions expire after a defined timeout period for security.

## Cloud Functions  

Overview of Cloud Functions used, their triggers, code, code documentation, and deployment.

1. `getRecommendations`
  - As an argument, takes one of the user's liked genres. By default, uses "Jazz".
  - Returns a JSON object including a number of songs that fit that genre.

Example:

<img width="330" alt="image" src="https://github.com/user-attachments/assets/bb9035ff-7436-46d9-8f93-6ca4050b89cd" />

2. `getSongMetadata`
  - As an argument, takes a number of 'queries' as JSON, each with a song title and artist.
  - Returns a list of songs with the appropriate metadata, using the same format as the `getRecommendations` cloud function.

## Database Security  

Firestore security rules are defined in the Firebase Console under the **Firestore Rules** tab. These rules control read/write access based on user authentication status. Only authenticated users can read/write specific documents, and additional rules ensure users can only modify their own data.

## Metrics/Analytics  

All metrics are collected using **Firebase Analytics**. The app tracks user engagement, retention, adoption, and task success through custom events and built-in tracking. Key events like account creation, Spotify linking, and recommendation interactions are logged directly from the frontend using Firebase’s analytics tools.

## Remote Configuration and A/B Testing

The app uses **Firebase Remote Configuration** together with **Firebase A/B Testing** to remotely adjust and test UI variations without requiring app updates. This is essential for improving user experience, testing new ideas, and ensuring smooth feature rollouts.

### Use Case: A/B Testing for Login/Signup Page

**Purpose:**  
A/B testing is conducted to experiment with the background color of the login/signup page to determine which variation offers better usability or visual appeal.

**Implementation Details:**
- **Remote Config Parameter**: Controls the background color value.
- **Firebase A/B Testing**: Users are randomly assigned to different variants where the background color differs.
- **FlutterFlow Integration**: Remote Config parameters are fetched by the app to dynamically adjust the UI based on the assigned variant.

**Experiment:**
- **Name**: Test Background Color
- **Start Date**: April 7, 2025
- **Duration**: 63 Days
- **Status**: Running
- **Type**: UI Variation
- **Users**: 1 (for now, limited test group)

---

### Automated Tests

In parallel, **FlutterFlow Automated Tests** are set up to ensure core app flows function correctly during and after experiments. These include:

| Test Name                    | Steps | Description |
|------------------------------|-------|-------------|
| log in test                  | 10    | Successful account login |
| onboarding smooth test       | 10    | Ensures onboarding process runs without errors |
| US5 User Settings - Navigation | 12 | Tests navigation through user settings |
| US5 User Settings - Log Out  | 3     | Verifies logout and redirection to login/signup page |

---

### Why This Matters

Using **Remote Config + A/B Testing** together allows product teams to:

- Experiment with new UI features safely.
- Collect user interaction data without deploying new versions.
- Adjust or rollback changes instantly if needed.
- Ensure critical paths remain stable through automated testing.

# YouTube Playback Flow Documentation
**Overview:**
This document provides a technical overview of the implementation for dynamically retrieving and playing YouTube videos based on recommended music tracks within the application. The process leverages the YouTube Data API to obtain the video information corresponding to a specific song and artist and displays the video inside a popup modal with an embedded YouTube player. The implementation ensures that the correct video is dynamically loaded each time the user initiates playback from a recommendation card.

**API Call: youtubeAPI:**
An API call named youtubeAPI is configured within FlutterFlow to query the YouTube Data API’s search endpoint. The API is designed to return the top video result for a given query consisting of a track name and artist.

**API Endpoint:**
https://www.googleapis.com/youtube/v3/search


**Query Parameters:**
part: snippet
type: video
maxResults: 1
q: Bound to the variable search_query
key: Bound to the variable api_key

The api_key variable contains the YouTube API key, while search_query is dynamically constructed by combining the track title and artist name from the current recommendation.

**API Response Heading:**
A typical API response returns a JSON object containing an array of search results under the items field. The relevant field extracted is $.items[0].id.videoId, representing the unique YouTube video identifier of the top search result. This value is mapped to a JSON path variable named videoId.
**Example of an API response:**

{
  "items": [
    {
      "id": {
        "videoId": "eVli-tstM5E"
      },
      "snippet": {
        "title": "Sabrina Carpenter - Espresso (Official Video)"
      }
    }
  ]
}

**Dynamic Query and Button Logic:**
When the user taps the play button on a recommendation card, the following sequence of actions occurs:
The search_query variable is dynamically generated by concatenating the track title and artist name using the formula trackItem.track + " " + trackItem.artist.


1. The youtubeAPI call is executed with the constructed search_query.
2. The API response is parsed to extract the videoId.
3. The application state variable youtubeId is updated with the retrieved videoId.
4. A dialog component named youtubePopup is opened to display the video.

**YouTube Playback Modal:**
The youtubePopup component is implemented as a popup dialog containing a YouTube Player widget. The player’s video URL is dynamically set by combining the base YouTube URL with the current youtubeId app state value. The URL formula is:
https://www.youtube.com/watch?v=${youtubeId}

By using the app state variable, the YouTube player inside the popup automatically loads the correct video each time the popup is opened.

**Playback Flow Summary:**
The complete playback flow operates as follows:
1. User taps the play button on a recommendation card.
2. search_query is generated based on the current card’s track and artist.
3. youtubeAPI is called with the generated search_query.
4. The API returns the videoId for the top search result.
5. The application state variable youtubeId is updated with the new videoId.
6. The youtubePopup dialog is opened.
7. The YouTube Player inside the popup loads the video using the constructed URL.

**Design Considerations:**
Using a popup component allows the YouTube Player to refresh its content by reinitializing each time the popup opens, thereby preventing stale data from persisting across different video loads. Binding the video URL to the global app state variable youtubeId ensures the most recent video is consistently displayed. Limiting the API call to maxResults=1 optimizes API quota usage while ensuring that only the top search result is used for playback.

**Limitations and Recommendations:**
Certain videos may be subject to YouTube’s embedding restrictions, which can prevent them from playing inside embedded players or in-app webviews. Additionally, modern browsers may require explicit user interaction (such as a click or tap) to initiate media playback. Future improvements could include error handling for missing or invalid videoId values, fallback mechanisms to open the video externally if embedding fails, or enhancements such as displaying the video’s title or thumbnail prior to launching the popup.

**Conclusion:**
This implementation enables dynamic video playback for recommended songs by integrating the YouTube Data API with an embedded YouTube Player inside a popup modal. Each recommendation card dynamically retrieves and plays the corresponding video, ensuring an interactive and up-to-date playback experience.










