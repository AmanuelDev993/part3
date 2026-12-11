# Phonebook Backend

A simple RESTful API built with Node.js and Express for managing phonebook contacts.

## Live Demo

- **API Base URL:** [https://part3-mvn9.onrender.com](https://part3-mvn9.onrender.com)
- **Persons Endpoint:** [https://onrender.com](https://onrender.com)
- **Info Endpoint:** [https://onrender.com](https://onrender.com)

## API Endpoints

- `GET /info` - Displays the total number of entries and the current request timestamp.
- `GET /api/persons` - Returns a JSON list of all phonebook entries.
- `GET /api/persons/:id` - Returns a single contact by ID.
- `POST /api/persons` - Adds a new contact (requires unique `name` and `number`).
- `DELETE /api/persons/:id` - Deletes a contact by ID.

## Setup & Run Locally

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the server:**
   ```bash
   npm start
   ```
   *(For development with auto-reload, run `npm run dev`)*

3. **Access the API:**
   The server runs on `http://localhost:3001`.
