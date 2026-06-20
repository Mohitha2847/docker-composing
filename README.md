# Docker Compose Multi-Container Application

## Overview

This project demonstrates Docker Compose by orchestrating multiple containers.

The application consists of:

- Flask web application
- MySQL database

## Project Structure

docker-compose-project

├── app

│   ├── app.py

│   ├── requirements.txt

│   └── Dockerfile

├── docker-compose.yml

├── README.md

└── assets

## Commands

docker compose up

docker compose down

docker ps

## Verification

The Flask application runs on:

http://localhost:5000

The MySQL database runs on:

http://127.0.0.1:5000
