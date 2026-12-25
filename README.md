# ATF To-Do App

A simple, secure to-do app with login, named lists, and per-account task storage.

## Live Demo
https://excelanijacob.github.io/atf-todo-app/

## Test Login
Email: test@atf.com
Password: Test12345

## Features
- Signup / Login with auth error messages (wrong email, wrong password, user not found)
- Passwords hashed with SHA-256 - no plain-text passwords stored
- Named Lists: Create, rename, delete lists (e.g. School, Work, Personal)
- Tasks inside lists: Add, Edit, Delete, Complete, Filter All / Active / Completed
- Server storage per-account + local backup, so tasks persist across devices
- Logout

## How It Works
- Users are stored per email with a password hash
- Each user's lists and tasks are saved under `atf_data_<email>` and synced to the server API via `fetch POST`
- On login, data is loaded for that account only

## How To Use
1. Sign Up with email + password (min 6 chars)
2. Login
3. Create a List, e.g. School
4. Add tasks inside that list
5. Check off tasks when done

## Tech
HTML, CSS, JavaScript (no framework)
GitHub Pages for hosting
