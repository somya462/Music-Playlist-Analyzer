# Music Analyzer & Management Dashboard

A comprehensive web-based platform built with Flask and MySQL for managing and analyzing music metadata. This application provides data-driven insights into user listening habits, track popularity, and genre distribution through dynamically generated visualizations.

## Table of Contents
- [Overview](#overview)
- [Core Features](#core-features)
- [System Architecture & Stack](#system-architecture--stack)
- [Project Structure](#project-structure)
- [Database Requirements](#database-requirements)
- [Installation & Setup](#installation--setup)

## Overview
The Music Analyzer serves as both a content management system and an analytics engine for a digital music library. It allows administrators to manage relational data between songs, artists, genres, and playlists, while offering robust visual analytics regarding playback statistics and user engagement.

## Core Features

* **Data Visualization & Analytics:** Utilizes Matplotlib to generate real-time base64-encoded charts. Tracks metrics such as songs per genre, top artists by track volume, average track duration, and overall playlist distribution.
* **Advanced Playlist Management:** Full CRUD (Create, Read, Update, Delete) functionality for playlists. Includes secure image upload handling for custom playlist thumbnails and relational mapping to add or remove individual tracks.
* **Global Search Engine:** A unified search interface that simultaneously queries the database for matching songs, artists, and genres.
* **Engagement Tracking:** Monitors internal listen events to identify top users, most played tracks, and recent playback history across the platform.

## System Architecture & Stack

* **Backend Framework:** Python / Flask
* **Database Management:** MySQL (`mysql-connector-python`)
* **Data Visualization:** Matplotlib
* **File Handling:** Werkzeug
* **Frontend:** HTML5, CSS3, Jinja2 Templating

## Project Structure

```text
.
├── static/
│   ├── uploads/                # Secure directory for uploaded playlist thumbnails
│   └── style.css               # Global stylesheet
├── templates/                  # Jinja2 HTML templates
│   ├── analytics.html
│   ├── base.html
│   ├── index.html
│   ├── playlists.html
│   └── (Additional modular templates...)
├── app.py                      # Main application logic and routing
├── test.py                     # Development and testing scripts
├── .env                        # Local environment variables (excluded from version control)
├── .gitignore                  # Version control exclusion rules
├── requirements.txt            # Project dependencies
└── README.md                   # Project documentation