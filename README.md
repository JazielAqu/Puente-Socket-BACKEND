# Puente Socket Backend

Puente Socket Backend is the realtime multiplayer service for Puente. It handles Socket.IO room events for game lobbies, player updates, game start broadcasts, and co-learning session progression.

Persistent data lives in the separate `project-api-puente` REST API. This service focuses on realtime coordination between connected browsers.

## Architecture

Puente uses three deployable services:

- `project-puente`: React + Vite frontend.
- `project-api-puente`: Express + Prisma + PostgreSQL REST API for persistent data.
- `Puente-Socket-BACKEND`: this Socket.IO service for realtime multiplayer events.

The frontend connects directly to this service with `socket.io-client`. The socket server keeps active room/session state in memory and broadcasts updates to all sockets in the same room.

## Tech Stack

- Node.js
- Express
- Socket.IO
- dotenv
- nodemon
- Render web service deployment

## Socket Events

Lobby events:

```text
reqCreate      client -> server, create a room for a game type
create         server -> client, return created room data
reqJoin        client -> server, join a room by code
roomUpdate     server -> room/client, broadcast updated room state
roomJoinError  server -> client, return invalid/full room message
exitRoom       client -> server, remove a socket from a room
startGame      client -> server, mark the room as active and broadcast
```

Co-learning events:

```text
setLesson      client -> server, initialize a shared lesson script
sessionUpdate  server -> room, broadcast shared co-learning session state
nextLine       client -> server, advance to the next dialogue line
finishLesson   client -> server, mark a co-learning lesson finished
endLesson      client -> server, clear the current co-learning lesson
```

## Local Setup

Install dependencies:

```bash
npm install
```

Create a local `.env` from `.env.example`:

```bash
cp .env.example .env
```

Example local `.env`:

```bash
PORT=3001
```

Run the socket server:

```bash
npm run dev
```

The frontend must point its Socket.IO client at this service. Local development usually uses `http://localhost:3001`; production uses the deployed Render socket service URL.

## Useful Scripts

```bash
npm run dev
npm start
```

## Deployment

Deploy this repository as a Render web service.

Required environment variables:

```bash
PORT=3001
```

The Socket.IO CORS configuration must allow the deployed frontend origin and any local development origins used for testing.

## Project Notes

This service stores active room and co-learning session state in memory. That is appropriate for the class/demo deployment, but a production version would move room/session state into Redis or a database-backed adapter so rooms survive restarts and scale across multiple instances.

## Authors

- Alex Cruz-Valencia
- Gaelle Valmir
- Elizabeth Dalton
- Jaziel Aquino
