# Smart Reminder & Streak Keeper

## Overview

Smart Reminder & Streak Keeper is a behavior-aware productivity assistant designed to help users avoid forgetting important events and prevent productivity streaks from breaking.

Unlike traditional reminder apps that rely only on fixed notifications, this system introduces intelligent features such as streak risk prediction and habit-based reminder timing.

The project explores ideas related to Human-Computer Interaction and intelligent productivity systems.

---

## Features

### Event & Birthday Tracker

* Add and manage personal events
* Track birthdays and get reminders one day in advance
* Dashboard showing upcoming events

### Alarm Reminder System

* Alarm sound plays when an event time arrives
* Popup notifications appear in the browser
* Automatic reminder checks every 30 seconds

### Streak Tracker

Track daily habits such as:

* Coding practice
* Studying
* Exercise

Each streak stores:

* Streak name
* Last completed date
* Current streak count

### Streak Protection Mode

If a user hasn't completed their streak for the day, the system sends reminder notifications to prevent the streak from breaking.

### Streak Risk Prediction

The system predicts when a streak is likely to break by analyzing user completion patterns and time of day.

Example:
If a user usually completes coding practice at 9 PM but hasn't done it yet, the system marks the streak as **High Risk** and triggers a reminder.

### Intelligent Reminder Prediction

The application learns user behavior by storing activity times and calculates an optimal reminder time based on historical patterns.

### Friendly Reminder Messages

The system generates motivational reminders such as:

* "Your coding streak is waiting for you 🔥"
* "Don't forget! Tomorrow is Rahul's birthday 🎂"

### Fail-Safe Alerts

If reminders are ignored, the system can escalate notifications using email alerts.

---

## Technologies Used

Backend

* Python
* Flask

Frontend

* HTML
* CSS
* JavaScript

Database

* SQLite

Other Tools

* APScheduler (task scheduling)

---

## Project Structure

smart-reminder/

app.py
scheduler.py
models.py
database.db
requirements.txt

templates/
  index.html
  add_event.html
  add_streak.html

static/
  style.css
  script.js
  alarm.mp3

---

## How to Run the Project

1. Clone the repository

git clone https://github.com/your-username/smart-reminder.git

2. Move into the project folder

cd smart-reminder

3. Install dependencies

pip install -r requirements.txt

4. Run the application

python app.py

5. Open in browser

http://localhost:5000

---

## Research Motivation

This project explores how adaptive reminder systems can improve productivity and habit consistency.

Traditional reminder systems rely on static notifications. In contrast, this system attempts to adapt reminder timing based on user behavior and streak patterns.

This work draws inspiration from research areas such as:

* Human-Computer Interaction
* Intelligent productivity systems
* Behavior-aware applications

---

## Future Improvements

* Mobile app version
* Integration with external platforms such as coding practice trackers
* Machine learning models for more accurate habit prediction
* Calendar API integration
* Cross-device synchronization

---

## Author

Sudhiksha
B.Tech Computer Science Engineering
