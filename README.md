# TaskFlow — Simple Task Manager

A responsive, browser-based task manager built with plain HTML, CSS, and JavaScript. No build step, framework, database, or subdirectories are required.

## Features
- Add, edit, and delete tasks
- Mark tasks as complete or active
- Optional description and due date
- High, medium, and low priority
- Search, filter, and sort tasks
- Overview counts and completion progress
- Saves tasks in the browser using `localStorage`
- Responsive layout for desktop and mobile

## Run locally
1. Extract the ZIP file.
2. Open `index.html` in a modern browser.

For local development, you can also use the VS Code Live Server extension.

## Deploy with GitHub and Vercel
1. Create a new GitHub repository.
2. Extract this ZIP and upload **all five files** directly into the repository's root (the top level). Do not put them inside a folder.
3. Commit and push the files to GitHub.
4. In Vercel, select **Add New → Project** and import the GitHub repository.
5. For Framework Preset, select **Other**.
6. Leave Build Command and Output Directory empty (or use `.` as the output directory if Vercel requires a value). There is no build step.
7. Click **Deploy**.

Vercel will serve `index.html` as the site entry point.

## Important data note
Tasks are stored locally in the browser on the device where they are created. They are not synced between devices or browsers. Clearing browser site data may remove saved tasks. For multi-device sync or user accounts, connect a backend/database in a future version.

## Project structure
All files are in the repository root:

- `index.html`
- `style.css`
- `script.js`
- `README.md`
- `vercel.json`
