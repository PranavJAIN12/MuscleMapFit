# MuscleMapFit

Fitness and exercise discovery web application built with **React**, **Axios**, and **React Router**.

**Live Demo:** [musclemapfit.vercel.app](https://musclemapfit.vercel.app)

---

## Key Features

- **Exercise Search & Body-Part Filtering** — Browse exercises by target body part (`BodyPart.js`, `SearchBar.js`)
- **Exercise Details & Video References** — Dedicated detail views (`ExercisePageDetails.js`) and related video listings (`ExerciseVideos.js`)
- **Theme Context** — Built-in theme switching via `ThemeContext.js`
- **API Integration** — Data fetching helpers in `src/Utils/FetchData.js` using Axios

## Tech Stack

- React (Create React App), React Router, Axios
- `react-scroll`, `react-spinners`, `react-tilt`

## Getting Started

```bash
git clone https://github.com/PranavJAIN12/MuscleMapFit.git
cd MuscleMapFit
npm install
```

Configure the exercise API key in your environment:

```env
REACT_APP_EXERCISE_API=
```

Start the app:

```bash
npm start
```

> **Security Note:** Avoid committing `.env` files containing live API keys to version control; keep credentials in local `.env` files ignored by `.gitignore`.

## Available Scripts

- `npm start` — Run in development mode
- `npm run build` — Build for production
- `npm test` — Run tests
