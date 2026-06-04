# 🍿 MovieMatch

MovieMatch is a real-time web application designed to put an end to the endless scrolling of movie nights. It allows a group of friends to create a room, vote on a curated selection of movies, and automatically calculates the perfect movie for everyone to watch based on group consensus.

## ✨ Features

* **Real-Time Lobbies:** Built with Socket.io, participants can see exactly when their friends join the room in real-time.
* **Movie Discovery:** Integrates with the [TMDB API](https://developer.themoviedb.org/docs) to fetch a fresh, highly-rated selection of popular movies for every session.
* **Interactive Voting:** Users vote "Like" or "Dislike" on a pool of movies.
* **Smart Tie-Breaking Algorithm:** Results are calculated based on the highest number of likes, fewest dislikes, and uses TMDB's global vote average as a tie-breaker.
* **Synchronized Game State:** The server keeps track of exactly how many people have voted and automatically triggers the results page once every participant has submitted their choices.

---

## 🛠️ Tech Stack

**Frontend:**
* React (with React Router)
* Socket.io-client
* Tailwind
* CSS (Custom styling)

**Backend:**
* Node.js & Express.js
* MongoDB & Mongoose (Database)
* Socket.io (Real-time bi-directional communication)
* Axios (External API fetching)

---

## 🚀 Installation & Setup

To run this project locally, you will need Node.js installed, a MongoDB database, and a free API key from TMDB.

### 1. Clone the repository
```bash
git clone https://github.com/gia-nghi159/MovieMatch
cd MovieMatch

### 2. Backend Setup
Navigate to the backend folder and install dependencies:
```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory and add your credentials:
```env
PORT=8000
MONGO_URI=your_mongodb_connection_string_here
TMDB_API_KEY=your_tmdb_api_key_here
```

Start the backend server:
```bash
node server.js
# Server should run on http://localhost:8000
```

### 3. Frontend Setup
Open a new terminal, navigate to the frontend folder, and install dependencies:
```bash
cd frontend
npm install
```

Start the React development server:
```bash
npm run dev
```

---

## 🎮 How It Works

1. **Host a Room:** A user creates a room by entering their name and the total number of people they expect to join. The app generates a unique 6-character Room ID.
2. **Join a Room:** Friends navigate to the "Join Room" page, enter their name, and input the host's Room ID.
3. **Start the Match:** Once the lobby is full, the host starts the session. The server fetches 10 random movies from TMDB and broadcasts them to everyone in the room.
4. **Vote:** Each participant votes *Like* or *Dislike* on each movie.
5. **Get Results:** Once the backend verifies that `total_votes == expected_participants * 10`, it tallies the score and reveals the winning movie (and runner-ups) to the whole group!

---

## 👥 Contributors

This project was built collaboratively by our group. 
* **[@yhafid1](https://github.com/yhafid1)**
* **[@gia-nghi159](https://github.com/gia-nghi159)**
* **[@pdphuong97](https://github.com/pdphuong97)**
* **[@sabrashid](https://github.com/sabrashid)**
