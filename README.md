# Phonebook Backend

This project implements the backend for the Phonebook application (Fullstack Open Part 3, steps 3.1 - 3.8).

## Features
- Provides phonebook data via REST API
- Endpoints:
  - `GET /api/persons` → returns all persons
  - `GET /api/persons/:id` → returns a single person by ID
  - `DELETE /api/persons/:id` → deletes a person
  - `POST /api/persons` → adds a new person (validates name & number)
  - `GET /info` → returns info page with count and timestamp
- Middleware:
  - JSON body parsing
  - Morgan logging (logs HTTP requests, including POST body)
  - Unknown endpoint handling

## Installation
```bash
git clone <your-repo-url>
cd phonebook-backend
npm install
```

## Running
```bash
npm run dev   # start with nodemon (auto-reload)
npm start     # start normally
```

## Dependencies
- express
- morgan
- nodemon (dev dependency)

## Notes
- Data is stored in-memory, so restarting the server resets the phonebook.
- `POST` requests validate:
  - Name and number must not be missing
  - Name must be unique

## Example
```bash
curl http://localhost:3001/api/persons
```
