# YouTube Companion Dashboard

A MERN stack application that helps YouTubers manage their videos, comments, and notes.

## Features

- **Direct Upload**: Quick link to upload unlisted videos via YouTube Studio.
- **Dashboard**: View and manage your latest uploaded videos.
- **Video Management**: Edit video titles and descriptions.
- **Comments**: View, reply to, and delete comments on your videos.
- **Notes & Ideas**: Save private notes for each video with tags.
- **Search**: detailed search/filter for notes.
- **AI Suggestions**: Get AI-generated title improvements.
- **Activity Logging**: All actions are logged in the database.

## Tech Stack

- **Frontend**: React (Vite), TailwindCSS, React Router, React Icons, Google Identity Services.
- **Backend**: Node.js, Express, Mongoose (MongoDB).
- **APIs**: YouTube Data API v3.

## Setup Instructions

1. **Clone the repository**
2. **Install dependencies**:
    ```bash
    npm install && npm run install-all
    ```
3. **Environment Variables**:
    - Create a `.env` file in `server/` with:
      ```
      PORT=5000
      MONGODB_URI=mongodb://localhost:27017/youtube-dashboard
      CLIENT_URL=http://localhost:5173
      ```
    - Update `client/src/main.jsx` with your `GOOGLE_CLIENT_ID`.
4. **Run the Application**:
    ```bash
    npm start
    ```
    - Frontend: `http://localhost:5173`
    - Backend: `http://localhost:5000`

## API Documentation

### Notes Endpoints

| Method   | Endpoint              | Description               | Body                                |
| :------- | :-------------------- | :------------------------ | :---------------------------------- |
| `GET`    | `/api/notes/:videoId` | Get all notes for a video | -                                   |
| `POST`   | `/api/notes`          | Create a new note         | `{ videoId, title, content, tags }` |
| `PUT`    | `/api/notes/:id`      | Update a note             | `{ title, content, tags }`          |
| `DELETE` | `/api/notes/:id`      | Delete a note             | -                                   |

### AI Endpoints

| Method | Endpoint                 | Description           | Body                            |
| :----- | :----------------------- | :-------------------- | :------------------------------ |
| `POST` | `/api/ai/suggest-titles` | Get title suggestions | `{ currentTitle, description }` |

### YouTube Helper Endpoints

| Method   | Endpoint                      | Description          | Body                     |
| :------- | :---------------------------- | :------------------- | :----------------------- |
| `GET`    | `/api/youtube/video/:id`      | Get video details    | -                        |
| `PUT`    | `/api/youtube/video/:id`      | Update video details | `{ title, description }` |
| `GET`    | `/api/youtube/comments`       | List comments        | `?videoId=...`           |
| `POST`   | `/api/youtube/comments/reply` | Reply to comment     | `{ parentId, text }`     |
| `DELETE` | `/api/youtube/comments/:id`   | Delete comment       | -                        |

## Database Schema

### `Note` Model
```javascript
{
    videoId: String,
    title: String,
    content: String,
    tags: [String],
    createdAt: Date
}
```

### `Log` Model
```javascript
{
    event: String,
    details: Object, // Mixed type
    timestamp: Date
}
```
