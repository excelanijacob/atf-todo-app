# Chip - Task Manager

A simple task manager. Sign Up, Login, create lists, add tasks.

## How to open
1. Open the GitHub Pages link for this repo
2. Sign Up with email + password
3. Default list is Chip 1
4. Add lists, add tasks, tick to complete, delete to remove

## How storage works
- Tasks are saved on a real server (kvdb.io) per account, so the same account sees the same tasks on a different phone/device.
- LocalStorage is used as offline backup only.

## Features
- Authentication: Sign Up / Login with hashed password
- List management: create / delete lists, Chip 1 is default
- Item management: add / complete / delete tasks
- Chip badge shows number of OPEN tasks, not total
- HTTPS via GitHub Pages
