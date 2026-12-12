# 🎬 CINELIST – Smart Movie Watchlist

**CINELIST** is a smart movie watchlist application that helps users discover movies, organize their personal watchlists, and keep track of their movie-watching progress.

The application aims to simplify movie tracking by bringing movie discovery, personalized watchlists, and OTT availability notifications together in one platform.

## ✨ Features

- **User Authentication:** Register and log in to access a personalized movie experience.
- **Movie Discovery:** Explore movies with details such as title, genre, language, and release date.
- **Personalized Watchlists:** Create and manage multiple watchlists.
- **Watch Status Tracking:** Organize movies into three categories:
  - Planned
  - Watching
  - Completed
- **OTT Availability Notifications:** Get notified when movies in your watchlist become available on OTT platforms. *(Planned feature)*
- **User-Friendly Interface:** Simple and intuitive movie-themed interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML | Frontend structure |
| CSS | Styling and responsive design |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | Backend API development |
| MySQL | Database management |
| TMDB API | Movie information and posters |
| Email Service | OTT availability notifications |

*The backend and external integrations are part of the planned development.*

## 🏗️ Project Architecture

CINELIST follows a client-server architecture.

1. **Frontend:** Provides the user interface for authentication, movie discovery, and watchlist management.
2. **Backend:** Handles user authentication, application logic, and communication between the frontend and database.
3. **Database:** Stores user details, movie information, watchlists, and movie-watching statuses.
4. **Movie API:** Fetches movie information from an external movie database API.
5. **Notification System:** Checks OTT availability and sends email notifications to users.

## 🗄️ Database Structure

The initial database design consists of the following tables:

- **Users:** Stores user registration and login details.
- **Movies:** Stores movie information.
- **Watchlists:** Stores watchlists created by users.
- **Mapping:** Connects movies with watchlists and maintains their watching status.

## 🚀 Getting Started

### Prerequisites

- A modern web browser
- Visual Studio Code or another code editor
- Node.js and npm *(for backend development)*
- MySQL Server *(for database integration)*

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/CINELIST.git
   ```

2. Navigate to the project directory:

   ```bash
   cd CINELIST
   ```

3. Open the project in Visual Studio Code.

4. Run the frontend by opening `login.html` in your browser.

*Backend setup instructions will be added once backend integration is completed.*

## 🔮 Future Enhancements

- Integrate live movie data using TMDB API.
- Implement secure user authentication.
- Connect the application with the MySQL database.
- Enable dynamic watchlist creation and management.
- Integrate OTT availability tracking.
- Implement automated email notifications.
- Improve responsiveness and overall user experience.

## 👥 Team

Developed as a collaborative project by a team of four members.

## 📌 Project Status

**Currently in development.**

The frontend interface has been developed. Backend integration, database connectivity, movie API integration, and OTT notification functionality are planned development components.

## 📄 License

This project is developed for educational purposes.
