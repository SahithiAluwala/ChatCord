# ChatCord – Real-Time Chat Application

ChatCord is a real-time chat application that allows users to join chat rooms and communicate with other users instantly. It uses Socket.IO for real-time, bidirectional communication between clients and the server.

## Features

- **Join Chat Rooms:** Users can join chat rooms using a username and room name.
- **Real-Time Messaging:** Send and receive messages instantly without refreshing the page.
- **Room-Based Communication:** Users can communicate only with members of their respective rooms.
- **User Notifications:** Receive notifications when users join or leave a chat room.
- **Active Users List:** View the list of users currently connected to a particular room.
- **Automatic Message Timestamps:** Display timestamps alongside chat messages.

## Tech Stack

- **Backend:** Node.js, Express.js
- **Real-Time Communication:** Socket.IO
- **Frontend:** HTML, CSS, JavaScript
- **Other Libraries:** 
  - `qs` – Parse URL query parameters.
  - `moment` – Format message timestamps.

## Project Structure

```text
ChatCord/
│
├── public/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── main.js
│   ├── chat.html
│   └── index.html
│
├── utils/
│   ├── messages.js
│   └── users.js
│
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ChatCord.git
```

### 2. Navigate to the project directory

```bash
cd ChatCord
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the server

For development:

```bash
npm run dev
```

Or:

```bash
npm start
```

### 5. Open the application

Visit:

```text
http://localhost:3000
```

Enter a username and room name to join a chat room.

## How It Works

1. A user enters a username and selects a chat room.
2. Socket.IO establishes a connection between the client and server.
3. The server registers the user and adds them to the selected room.
4. Users can exchange messages in real time.
5. Room members receive notifications when someone joins or leaves.
6. The active users list updates automatically when users connect or disconnect.

## Key Concepts Implemented

- Node.js event-driven architecture
- Express.js server and static file serving
- HTTP server creation
- Socket.IO connection and disconnection events
- Room-based messaging and broadcasting
- Client-server event communication
- DOM manipulation and event handling
- JavaScript array methods (`push`, `find`, `findIndex`, `filter`, `splice`)

## Future Improvements

- Private messaging between users
- User authentication and authorization
- Persistent message storage using a database
- Online user status
- Message history
- Improved mobile responsiveness

---

**Author:** Aluwala Sahithi

**Project:** ChatCord – Real-Time Chat Application
