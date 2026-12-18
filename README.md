# Note Taker

This Express application lets you write, save and delete notes. It keeps the notes in a JSON file on the server.

> **Context:** I made this project in 2021 as homework for the Columbia Engineering Full Stack Web Development Boot Camp (Unit 11). The boot camp supplied the assignment and some starter code. I do not maintain this project. For my current work, see [pgpguru.github.io](https://pgpguru.github.io/).

![Note Taker demo](screenshots/Demo_(Note-Take).gif)

## Functions

- Shows a list of saved notes.
- Saves a new note with a title and text.
- Deletes a note.

## API

| Route | Function |
| --- | --- |
| `GET /api/notes` | Returns all notes |
| `POST /api/notes` | Saves a note and gives it an ID |
| `DELETE /api/notes/:id` | Deletes the note with that ID |

## Technology

| Part | Technology |
| --- | --- |
| Server | Node.js, Express |
| Storage | JSON file (`db/db.json`) |
| Page | HTML, CSS, JavaScript |

## Install

1. Install [Node.js](https://nodejs.org/) 16. This project uses packages from 2021. Later Node.js versions can show errors.
2. Clone the repository:
   ```bash
   git clone https://github.com/pgpguru/verbose-octo-computing-machine.git
   ```
3. Go to the project folder:
   ```bash
   cd verbose-octo-computing-machine
   ```
4. Install the dependencies:
   ```bash
   npm install
   ```

## Start the application

1. Start the server:
   ```bash
   npm start
   ```
2. Open [http://localhost:3001](http://localhost:3001) in a web browser.

There is no live demo. GitHub Pages cannot run an Express server.
