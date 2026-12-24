# DSA War

A focused data structures and algorithms practice dashboard built with React, Vite, and Firebase. It organizes DSA topics, tracks daily progress and streaks, records notes, and supports exporting and importing learning state.

## Features

- Topic-wise DSA checklist with search and filtering
- Completion progress, activity heatmap, streaks, and daily goals
- Per-topic notes and resumable learning flow
- Light and dark themes
- Local progress persistence with import/export
- Coding practice view powered by Monaco Editor
- Firebase integration for application data

## Tech Stack

- React 19
- Vite 6
- TypeScript and JavaScript
- Tailwind CSS
- Monaco Editor
- Firebase
- Framer Motion

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
npm install
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

### Production Build

```bash
npm run build
npm run preview
```

## Configuration

Firebase settings are configured in `src/firebase.js`. Add valid Firebase project credentials before enabling synchronization features.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |

