# React Quiz App

A frontend learning project completed as part of Vital Skills internship work in 2024. The app provides a multi-screen quiz experience, using React for the interface, React Router for navigation, and Redux for state management.

## Features

- Home and quiz setup screens
- Question-by-question quiz flow
- Result screen
- Redux state management across routes
- Reusable React components and CSS styles

## Run locally

```bash
cd ReactQuizApp
npm ci
npm start
```

The app is served by Create React App. This project uses an older version of `react-scripts`; use a compatible Node.js environment if the legacy toolchain fails on a newer version. See `ReactQuizApp/package.json` for the dependency versions.

## Structure

```text
ReactQuizApp/
  public/
  src/
    components/
    redux/
    styles/
    App.js
    questions.js
  package.json
  package-lock.json
```

Generated dependencies are excluded from version control. The lockfile is retained for reproducibility.

## Project status

This is an archived learning exercise in the sense of portfolio progression, not a production-ready application. It is kept to demonstrate earlier work with component-based interfaces and client-side state management.
