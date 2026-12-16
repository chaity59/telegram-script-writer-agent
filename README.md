# Telegram Script Writer Agent

An AI-powered Script Writer Agent built with n8n and Google Gemini to generate creative and engaging scripts automatically.

## Project Overview

Telegram Script Writer Agent is an AI-powered automation workflow that helps users generate scripts based on their topics and requirements.

Users submit their name, email, and script topic through an n8n form. The AI Agent processes the topic and generates a structured script.

The generated script is then delivered through Telegram and Gmail.

## Features

- AI-powered script generation
- Automated form submission
- Google Gemini integration
- Telegram message delivery
- Email delivery through Gmail
- Conversation memory support
- Supports multiple script categories

## Script Categories

- YouTube Videos
- Social Media Content
- Advertisements
- Podcasts
- Educational Videos
- Storytelling
- Chatbot Conversations

## Technologies Used

- n8n
- Google Gemini
- Telegram Bot API
- Gmail
- AI Agent
- Simple Memory

## Workflow

1. User submits the form with their name, email, and script topic.
2. n8n receives the form data.
3. AI Agent processes the topic using Google Gemini.
4. The agent generates a structured script.
5. The generated script is sent through Telegram.
6. The script is also delivered via email.

## Setup Instructions

1. Download the workflow JSON file.
2. Import it into your n8n instance.
3. Configure your Google Gemini credentials.
4. Connect your Telegram Bot credentials.
5. Connect your Gmail account.
6. Configure the required Telegram Chat ID.
7. Activate the workflow and test it.

## Security Note

This repository contains a sanitized workflow export. Users must configure their own API credentials and account connections before running the workflow.

## Author

**Samia Chaity**

AI Automation & Workflow Developer

GitHub: https://github.com/chaity59


## Workflow Screenshot

![Telegram Script Writer Workflow](workflow.png)
