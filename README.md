# Student Management System (Angular)

A simple Student Management System built with Angular standalone components, Reactive Forms, and Bootstrap 5.

## Features
- Add students via a validated Reactive Form (Name required, Age ≥ 18, Grade 0–100)
- Auto-calculated Pass/Fail status (Grade ≥ 50 = Passed)
- Performance label: Excellent / Very Good / Good / Pass / Failed
- Delete students
- Toggle (show/hide) student details per card
- Search by name
- Sort by grade (ascending/descending)
- Passed/Failed counters
- Show/Hide the whole list
- "No Students Found" empty state
- Green border/status for passed students, red for failed

## Project structure
```
src/app/
  models/
    student.interface.ts
  services/
    student-service.service.ts
  components/
    student-form/     -> Reactive Form, emits (studentAdded)
    student-card/      -> displays one student, emits (deleteClicked)
    student-list/      -> search, sort, counters, renders student-card list
  app.ts / app.html    -> root component wiring everything together
```

## Run locally
```bash
npm install
npm start
```
App runs on http://localhost:4200

## Build
```bash
npm run build
```

## Deploy to GitHub Pages

This project already has `angular-cli-ghpages` set up as a dev dependency and a `deploy` script.

1. Create a new empty repo on GitHub (e.g. `student-management`) and push this project to it:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Student Management System"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

2. Deploy:
   ```bash
   npm run deploy
   ```
   This builds the app with the correct `--base-href` (matching your repo name) and pushes the `dist` output to the `gh-pages` branch.

3. In your GitHub repo settings → Pages, make sure the source is set to the `gh-pages` branch (angular-cli-ghpages sets this automatically the first time you run `npm run deploy`).

4. Your app will be live at:
   ```
   https://<your-username>.github.io/<repo-name>/
   ```

**Important:** If your repo name is not `student-management`, edit the `deploy` script in `package.json` and change `--base-href=/student-management/` to `--base-href=/<your-repo-name>/`.
