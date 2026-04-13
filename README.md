# 🎬 Movie Review Web App

A full-stack web application where users can browse movies and add, update, or delete reviews. The application uses a frontend built with HTML, CSS, and JavaScript, and a backend powered by Node.js, Express, and MongoDB.

---

## 🚀 Features

* 🔍 Browse popular movies (via external API)
* 📝 Add reviews for movies
* ✏️ Edit existing reviews
* 🗑️ Delete reviews
* 🔄 Dynamic UI updates with JavaScript
* 🌐 RESTful API integration

---

## 🛠️ Tech Stack

### Frontend

* HTML
* CSS
* JavaScript (DOM manipulation, Fetch API)

### Backend

* Node.js
* Express.js

### Database

* MongoDB (Atlas)

---

## 📁 Project Structure

```
project-root/
│
├── frontend/
│   ├── index.html
│   ├── movie.html
│   ├── script.js
│   ├── movie.js
│   └── style.css
│
├── backend/
│   ├── index.js
│   ├── dao/
│   │   └── reviewsDAO.js
│   ├── api/
│   │   └── reviews.controller.js
│   └── routes/
│       └── reviews.route.js
│
├── package.json
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```
git clone https://github.com/your-username/movie-review-app.git
cd movie-review-app
```

---

### 2. Install backend dependencies

```
cd backend
npm install
```

---

### 3. Setup MongoDB

* Create a cluster on MongoDB Atlas
* Add your IP to Network Access
* Create a database user
* Replace your connection string in `index.js`:

```
mongodb+srv://<username>:<password>@cluster.mongodb.net/
```

---

### 4. Run the backend server

```
node index.js
```

Server runs on:

```
http://localhost:5500
```

---

### 5. Run the frontend

* Open `frontend/index.html` in browser
  OR
* Use Live Server in VS Code

---

## 🔗 API Endpoints

| Method | Endpoint                    | Description             |
| ------ | --------------------------- | ----------------------- |
| GET    | `/api/v1/reviews/movie/:id` | Get reviews for a movie |
| GET    | `/api/v1/reviews/:id`       | Get single review       |
| POST   | `/api/v1/reviews/new`       | Add new review          |
| PUT    | `/api/v1/reviews/:id`       | Update review           |
| DELETE | `/api/v1/reviews/:id`       | Delete review           |

---

## 🧠 Key Learnings

* Understanding frontend vs backend execution environments
* Handling REST APIs using Fetch
* Debugging common issues like:

  * `location is not defined`
  * Incorrect API endpoints
  * JSON parsing errors
* Working with MongoDB and ObjectId
* DOM manipulation and dynamic rendering

---

## 🐞 Common Issues Faced

* Running frontend code using Node.js
* Incorrect API URL construction
* Variable naming mismatches causing silent failures
* Handling asynchronous fetch requests

---

## 📌 Future Improvements

* Add user authentication (login/signup)
* Improve UI/UX design
* Add ratings system
* Deploy the app (Render / Vercel / Netlify)

---

## 🙌 Acknowledgements

* The Movie Database (TMDB) API
* MongoDB Atlas
* Node.js & Express documentation

---

## 📬 Contact

Feel free to connect for feedback or collaboration!

---

⭐ If you found this project helpful, give it a star!
