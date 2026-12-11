# Part 3 - Phonebook Backend

A simple RESTful API built with Node.js and Express for managing phonebook contacts (Full Stack Open Part 3).


## Project Structure

```text
part3/
└── phonebookBackend/   # Express server & API routes
```

## API Endpoints

- `GET /info` - Displays the total number of entries and the current request timestamp.
- `GET /api/persons` - Returns a JSON list of all phonebook entries.
- `GET /api/persons/:id` - Returns a single contact by ID.
- `POST /api/persons` - Adds a new contact (requires unique `name` and `number`).
- `DELETE /api/persons/:id` - Deletes a contact by ID.

## Setup & Run Locally

1. **Navigate to the backend folder:**
   ```bash
   cd phonebookBackend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the server:**
   ```bash
   npm start
   ```
   *(For development with auto-reload, run `npm run dev`)*

4. **Access the API:**
   The server runs on `http://localhost:3001`.
