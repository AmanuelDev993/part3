# Phonebook Backend

A RESTful API built with Node.js, Express, and MongoDB (Mongoose) for managing phonebook contacts.

## Live Demo

- **API Base URL:** [https://part3-mvn9.onrender.com](https://part3-mvn9.onrender.com)

## API Endpoints

- `GET /info` - Displays the total number of entries stored in the database and the current request timestamp.
- `GET /api/persons` - Returns a JSON list of all phonebook entries.
- `GET /api/persons/:id` - Returns a single contact by ID.
- `POST /api/persons` - Adds a new contact to the database (requires `name` and `number`).
- `PUT /api/persons/:id` - Updates an existing contact's phone number by ID.
- `DELETE /api/persons/:id` - Deletes a contact by ID.

## Setup & Run Locally

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables:**
   Create a `.env` file in the root directory and add your MongoDB connection string and port:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   PORT=3001
   ```

3. **Start the server:**
   ```bash
   npm start
   ```
   *(For development with auto-reload, run `npm run dev`)*

4. **Access the API:**
   The server runs on `http://localhost:3001`.

## Code Quality & Linting

This project uses **ESLint** (`eslint.config.mjs`) with `@stylistic/eslint-plugin` to enforce consistent formatting and catch common errors (2-space indentation, single quotes, no semicolons, strict equality `===`, and Unix line endings).

To run the linter:
```bash
npm run lint
```
