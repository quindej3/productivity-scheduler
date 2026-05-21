# Productivity Scheduler

A browser-based productivity app where users schedule tasks, complete them with photo proof, and compete for medals on a leaderboard. Supports both solo and multiplayer modes.

Live Demo: Open index.html in any browser — no installation needed.

---

## Features

- Voice scheduling — tap the mic and speak your task name (works in Chrome)
- Manual task scheduling with name, date, user, and priority level
- Three priority levels: low (5 pts), medium (10 pts), high (20 pts)
- Photo proof — upload a photo when you complete a task to verify it
- Solo mode — track your own progress and points
- Multiplayer mode — compete with friends on the leaderboard
- Medals awarded to top 3 most productive users (gold, silver, bronze)
- Stats dashboard showing total tasks, completed tasks, and your points

---

## How it works

1. Add a task using your voice or the manual form
2. Set the date, assign it to a user, and choose a priority
3. When you complete the task, tap "Done + Photo" and upload a picture as proof
4. Points are awarded based on priority level
5. Check the leaderboard to see who is the most productive

---

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML | Page structure |
| CSS | Styling and layout |
| JavaScript | App logic and interactivity |
| Web Speech API | Voice input for task scheduling |
| FileReader API | Photo upload and preview |

---

## How to Run

1. Download or clone the repository
2. Open index.html in Google Chrome
3. No server or installation needed
4. Voice feature requires Chrome and microphone permission

---

## Project Structure

```
productivity-scheduler/
├── index.html       # Main page structure
├── style.css        # Styling and layout
├── script.js        # App logic, voice, photo, leaderboard
└── README.md        # Project documentation
```

---

## Author

Justin Quinde
- GitHub: https://github.com/quindej3
- Email: quindej3@montclair.edu

---

## License

This project is open source and available under the MIT License.
