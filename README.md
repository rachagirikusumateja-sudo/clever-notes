# NotesFlashcard AI

This version is intentionally small and easy to understand.

This is a lightweight React application focused on the core study experience.

## Technologies

- HTML: `index.html` is the entry HTML document.
- CSS: `src/styles.css` contains the complete UI design.
- React + JSX: all visible pages and components.
- JavaScript: React logic and the simulated API.
- Vite: development server and build tool.
- localStorage: simple local persistence.

There is NO:

- Express server
- MongoDB
- JWT
- Real backend
- Real AI API key

The AI generation is simulated inside:

`src/services/api.js`

That keeps the application easy to run while preserving a clean path to a real backend later.

## Run

Open the extracted project folder in VS Code.

Run:

```bash
npm install
npm run dev
```

Then open the URL printed by Vite.

## If npm gives an error

First check:

```bash
node -v
npm -v
```

Use Node.js 18 or newer.

IMPORTANT:

Open the terminal in the folder that contains:

- package.json
- index.html
- vite.config.js
- src/

Then run `npm install`.

Do NOT run `npm install` from the parent folder.

## Demo flow

Home
→ Register
→ Dashboard
→ Generate
→ type a topic
→ choose answer length
→ Generate Flashcards
→ click a card
→ card flips
→ delete a card
→ show Keyword Flow
→ My Groups
→ open Deck
→ Study Mode

## Project explanation

"NotesFlashcard is a React-based AI-driven study assistant. The user provides notes or a topic. The frontend sends the data through a separated API service layer. In this version, the AI response is simulated locally, and the generated questions and answers are displayed as interactive flip cards. The same service layer can later be connected to a real AI API and backend."

## Folder structure

NotesFlashcard/
│
├── index.html
├── package.json
├── vite.config.js
│
└── src/
    ├── App.jsx
    ├── main.jsx
    ├── data.js
    ├── styles.css
    │
    ├── components/
    │   ├── Navbar.jsx
    │   ├── Footer.jsx
    │   ├── Flashcard.jsx
    │   ├── FlashcardForm.jsx
    │   └── KeywordFlow.jsx
    │
    ├── pages/
    │   ├── Home.jsx
    │   ├── Login.jsx
    │   ├── Register.jsx
    │   ├── Dashboard.jsx
    │   ├── Generate.jsx
    │   ├── MyGroups.jsx
    │   └── Deck.jsx
    │
    └── services/
        └── api.js
