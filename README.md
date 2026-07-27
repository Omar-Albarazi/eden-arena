# Eden Arena

> **The AI arena to end all others.**

**Eden Arena** is an AI model battle platform that pits leading AI models against one another to produce an unbiased, community-driven ranking system. Users compare anonymous model outputs, vote for the better response, and help build a more representative leaderboard.

![Eden Arena interface](docs/screenshots/Arena.png)

This repository includes:

- An introduction to how Eden Arena works
- An overview of the project's architecture
- Instructions for running the project locally

---

# Table of Contents

- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Project Architecture](#project-architecture)
  - [Frontend](#frontend)
  - [Backend](#backend)
- [Rate Limiting & Session Limits](#rate-limiting--session-limits)
- [Matchmaking & Elo](#matchmaking--elo)
- [Contributing](#contributing)
- [License](#license)

---

# Installation

Clone the repository:

```sh
git clone https://github.com/Omar-Albarazi/eden-arena.git
```

Install the project dependencies:

```sh
cd eden-arena/server
npm install
```

Create a `.env` file by copying the example:

```sh
cp .env.example .env
```

Initialize the database:

```sh
node setupDb.js
```

Start the server:

```sh
npm run start
```

By default, the application runs at **http://localhost:5000**.

---

# Environment Variables

The server requires a `.env` file with the following variables:

```env
PORT=5000
EDEN_API_KEY=your-api-key-here
SESSION_SECRET=super-long-random-string-here
```

### PORT

The port the Express server listens on.

### EDEN_API_KEY

Your Eden AI API key used for text, image, video, and TTS generation.

### SESSION_SECRET

A long, random string used to securely sign user sessions.

You can generate one with Node.js:

```sh
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

or with OpenSSL:

```sh
openssl rand -hex 64
```

---

# Project Architecture

The project is split into two main components:

## Frontend

The frontend is built using plain **HTML**, **CSS**, and **JavaScript**.

Its responsibilities include:

- Sending requests to the backend
- Displaying generated content
- Managing the voting interface
- Providing a clean and responsive user experience

![Voting interface](docs/screenshots/Vote_results.png)
---

## Backend

The backend follows a conventional Express project structure, with separate directories for:

- Routes
- Controllers
- Middleware
- Utilities
- Database logic

### Database

When the application starts, the database stores all persistent information, including:

- Battles
- User prompts
- Votes
- AI models

### Controllers

#### Arena Controller

Handles general arena functionality by exposing data to the frontend, including:

- Leaderboards
- Battle history
- Vote statistics
- Available models

![Leaderboard](docs/screenshots/Leaderboard.png)

#### Image Controller

Responsible for image generation.

Workflow:

1. Receive a prompt from the frontend.
2. Send a generation request to the Eden AI API.
3. Receive the generated images.
4. Return the images to the frontend.

#### Video Controller

The video generation pipeline is similar to image generation but introduces **polling**, since video generation is asynchronous.

Workflow:

1. Receive a prompt.
2. Submit a generation request.
3. Poll the API until the video is ready.
4. Return the completed video.

The polling logic is implemented in:

```text
utils/polling.js
```

#### Text & TTS Controllers

The Text and Text-to-Speech controllers are currently placeholders and have not yet been fully implemented or tested.

---

# Rate Limiting & Session Limits

Since Eden Arena relies on paid third-party AI APIs, the backend enforces usage limits to prevent abuse, control costs, and ensure fair access for all users.

## Hourly Rate Limits

The API uses **express-rate-limit** to limit generation requests over a rolling one-hour window.

Whenever possible, limits are tracked using the user's session ID. If a session is unavailable, the client's IP address is used instead.

| Generation Type | Requests per Hour |
|-----------------|------------------:|
| Text | 10 |
| Image | 5 |
| Video | 3 |
| Text-to-Speech | 5 |

Exceeding these limits returns an error whenever the user sends a generation request.

---

## Session Limits

In addition to hourly rate limiting, every user session has a maximum number of generations.

| Generation Type | Maximum per Session |
|-----------------|--------------------:|
| Text | 50 |
| Image | 20 |
| Video | 5 |
| Text-to-Speech | 20 |

These counters are stored in the session and increase after each successful generation request.

---

# Matchmaking & Elo

One of Eden Arena's primary goals is to produce **fair and representative rankings**.

Instead of choosing models completely at random, the matchmaking system prioritizes models that have participated in fewer battles. This helps ensure that every model receives a balanced number of comparisons before rankings begin to stabilize.

Matchmaking implementation:

```text
utils/matchmaking.js
```

Model rankings are calculated using the standard **Elo rating system**, the same algorithm used in chess and many competitive games.

Implementation:

```text
utils/elo.js
```

---

# Contributing

Contributions are always welcome.

If you'd like to improve Eden Arena, feel free to open an issue, submit a pull request, or suggest new features.

Project contributors can be found here:

https://github.com/Omar-Albarazi/eden-arena/graphs/contributors

Special thanks to @Fadwa74 for handling the frontend development of Eden Arena.

---

# License

This project is licensed under the terms of the LICENSE file included in this repository.

