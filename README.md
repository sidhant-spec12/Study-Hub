# StudyHub

A static educational portal for **Class 9–12** students built for a hackathon, featuring student sign-in/sign-up, progress tracking, structured notes with derivations, interactive MCQs, and hard practice questions.

## Features

- **Authentication (`login.html`):** Sign In and Sign Up flow (with quick demo sign-up support and session persistence).
- **Student Dashboard (`dashboard.html`):**
  - Student profile banner (Name & Email) with Logout redirect to `login.html`.
  - Overall and class-wise **Completed %** progress bars.
  - Hierarchical navigation: **Class (9–12) → Subject (Science/Physics, Maths, English, Social Science) → Chapter**.
  - **Notes & Derivations** with exam traps and **Mark Chapter Complete** toggle.
  - **Practice Hub:** 24 interactive MCQs per chapter (with live score & reset) + subjective/hard questions with hints and solutions.
- **Zero-Backend Persistence:** Uses browser `localStorage` for accounts, active session, chapter completion, and quiz answers.

## Project Structure

```text
notes-hub/
├── login.html
├── dashboard.html
└── README.md
