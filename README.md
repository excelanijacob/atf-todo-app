# Chip - Task Manager

A simple task manager. Sign Up, Login, create lists, add tasks.

## Tech Stack
- HTML, CSS, JavaScript (no framework)
- GitHub Pages for HTTPS hosting
- kvdb.io as server storage (key-value server)
- Web Crypto SHA-256 for password hashing
- LocalStorage as offline backup only

## How to open / Setup
1. Open https://excelanjacob.github.io/att-todo-app/
2. Sign Up with email + password
3. Default list is Chip 1
4. Add lists, add tasks, tick to complete, Edit to rename task, Delete to remove

## How storage works
- Tasks are saved on a real server (kvdb.io) per account, so same account sees same tasks on different device/phone.
- LocalStorage is used as offline backup only.

## Features
- Auth: Sign Up / Login with SHA-256 hashed password
- List management: create / rename / delete lists with confirmation popup, Chip 1 is default
- Item management: add / edit / complete / delete tasks
- Chip badge shows number of OPEN tasks
- HTTPS via GitHub Pages

## Known Issues
- No password reset yet
- Server is a free key-value store, not a full database
- No offline sync queue - if offline, changes save locally and need re-save when online
