# Attendance Recording System

A simple attendance system for students and employees. Built with Node.js, Express, and SQLite.

## Features

- Time In / Time Out using an ID number
- Marked **Late** if Time In is after 8:00 AM, **Completed** once they time out
- Add, edit, delete, and search students/employees
- Attendance records with search and date filter
- Dashboard: total people, today's attendance, currently present, and absent count
- One attendance record per person per day

## Tech Stack

- Node.js
- Express 5
- better-sqlite3

## Installation

1. Clone the repo
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
