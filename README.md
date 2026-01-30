## 🎵 Music Station

An AI-Powered Music Streaming & Community Platform bridging Spotify and YouTube.

Music Station offers an optimized audiovisual experience by combining Spotify's vast music metadata with YouTube's video resources. It features a sleek dark-mode UI and a personalized recommendation system powered by Google's Gemini AI.

### 1. Project Overview

*   **Timeline:** November 2025 – December 2025
*   **Role:** Individual Project (Full Stack)
*   **Goal:** To build a seamless streaming service that integrates multiple third-party APIs with a robust proprietary backend.

### 2. Tech Stack

| Category    | Technology                                                              |
| ----------- | ----------------------------------------------------------------------- |
| Frontend    | Next.js 13+ (App Router), React, Tailwind CSS, Lucide Icons            |
| Backend     | Spring Boot 3.x, Spring Security, Spring Data JPA                       |
| Database    | Oracle Database (Docker Container)                                      |
| DevOps      | Docker, Docker Compose                                                  |
| Auth        | JWT (Json Web Token), OAuth 2.0 (Naver)                               |
| External APIs | Spotify API, YouTube Data API v3, Google Gemini API, Perspective API |

### 3. Key Features

#### 🏠 Main Dashboard





https://github.com/user-attachments/assets/593b0aef-76d9-4ae6-8ddf-ec5c6d24690a" />

*   **Home Screen:** Prioritizes accessibility by displaying trending music and personalized recommendations front and center.
*   **Sidebar Navigation:** Provides instant access to Home, Search, Library, and other key menus.
*   **Immersive UI:** Designed with a sophisticated dark mode, accented with vibrant point colors for a modern streaming aesthetic.

#### 🎹 Intelligent Streaming & Player





https://github.com/user-attachments/assets/30b6183c-93bd-4ebb-bdfe-28dd766ba563" />

*   **Smart Video Matching:** Automatically queries the YouTube Data API using track details (Title, Artist) from Spotify to find and play the best matching official music video or audio.
*   **Persistent Global Player:** The music never stops. Implemented global state management so the player continues running smoothly even while navigating between pages.
*   **Video Modal:** Offers a layer-popup video player for users who want a focused, high-quality viewing experience.

#### 🔍 Integrated Search & Library





https://github.com/user-attachments/assets/80faff08-2cbc-4b37-a1e0-1bf485807e48" />





https://github.com/user-attachments/assets/626bf738-0ec1-4a53-b79d-8b44300a55c0" />

*   **Unified Search Engine:** goes beyond simple text matching. It pulls high-quality metadata (Album Art, Release Date, Artist Info) from Spotify for a rich search experience.
*   **My Library:** Clicking the 'Heart' icon instantly saves the track data to the Oracle DB. Users can view their saved collection in chronological order and play them immediately.

#### 🔐 Authentication (Auth & Sign Up)





https://github.com/user-attachments/assets/64cf8c3d-42ae-4186-8035-d9fe1e8564a7" />





https://github.com/user-attachments/assets/46227ebe-1802-478a-8962-c9ef5d7e148b" />





https://github.com/user-attachments/assets/b8d41268-f072-4fe4-a86b-2779c8cfb88e" />

*   **Robust Sign-Up:** Includes real-time email duplication checks and password validation. Passwords are securely hashed and stored using BCrypt.
*   **Flexible Login:** Supports both custom email authentication (Spring Security) and Social Login via Naver (OAuth 2.0).
*   **JWT Session Management:** Maintains user sessions via JWT tokens upon successful login and implements Protected Routes to restrict access for non-logged-in users.

#### ⚙️ User Settings





https://github.com/user-attachments/assets/f590e96e-53f8-47ca-883a-25f8ed7ed448" />

*   **Profile Management:** Provides an intuitive interface for users to update their personal information, such as nicknames.

#### 🤖 AI DJ & Clean Bot (AI Features)





https://github.com/user-attachments/assets/965469a3-7a80-42ae-b828-6c3328626003" />





https://github.com/user-attachments/assets/56753a07-20b1-4864-9644-c45dc5b8dd85" />

*   **Gemini-Powered Recommendations:** An interactive chatbot UI where users can talk to the AI to get personalized song suggestions based on their mood or preferences.
*   **Community Governance (Clean Bot):** Integrated the Perspective API to analyze comments in real-time. If toxicity scores exceed the threshold, the system automatically blocks the comment and suggests refined language to the user.

#### 👤 My Page





https://github.com/user-attachments/assets/be5ca4a8-53ed-417d-874e-8c03c1681af2" />

*   **Profile Overview:** A card-style UI displaying the user's nickname, email, and linked account type (e.g., Naver).
*   **Shortcuts:** Quick access to the "Liked Songs" collection.
*   **Account Management:** Includes features for updating profile details, adding multi-accounts, and a secure logout button that invalidates the session token.

### 4. Architecture

#### 🐳 Infrastructure with Docker

Used Docker Compose to streamline the database setup and maintenance.

yaml
version: '3.8'
services:
  oracle-db:
    image: gvenzl/oracle-xe:slim
    container_name: music-db
    ports:
      - "1522:1521"
    environment:
      - ORACLE_PASSWORD=your_password
    volumes:
      - ./oracle-data:/opt/oracle/oradata




### 5. Troubleshooting

#### ⚡ Issue 1: Handling OAuth2 Callbacks

*   **The Problem:** After a successful Naver login, the backend redirected to the frontend, but the client couldn't capture the JWT token properly.
*   **The Solution:** Created a dedicated app/auth/callback page. This page parses the JWT from the URL query parameters, safely stores it in local storage, and then redirects the user to the home page.

#### 🕒 Issue 2: Time Synchronization (Client vs. Server)

*   **The Problem:** Timestamps on guestbook posts were inconsistent because the server time differed from the user's local time.
*   **The Solution:**
    *   **Server:** Recorded standard timestamps using `@CreationTimestamp` in the entity.
    *   **Client:** Formatted the time to Korea Standard Time (KST) using `toLocaleString('ko-KR')` when rendering to ensure consistency.
