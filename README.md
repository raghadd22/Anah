# Anah – Arabic Emotion-Aware Journaling Web App

A personal mental-wellbeing journal that understands your emotions.

Anah (أناه) is a web application designed to help users express, track, and analyze their emotions through a daily journaling experience.
The system combines traditional NLP through lexicon-based emotion analysis with a future fine-tuned Arabic transformer model, MARBERTv2, to detect emotional patterns from user-written Arabic text.

---

## Website Preview

### Landing Page

![Landing Page](screenshots/01-landing-page.jpg)

### Home Dashboard

![Home Dashboard](screenshots/06-home-dashboard.jpg)

### Daily Tasks and Progress

![Daily Tasks](screenshots/07-daily-tasks-section.jpg)

![Task Progress](screenshots/08-task-progress-update.jpg)

### Smart Assistant Chat

![Smart Assistant Chat](screenshots/09-smart-assistant-chat.jpg)

### Journal Page

![Journal Page](screenshots/10-journal-page.jpg)

### Journal Achievements and History

![Journal Achievements](screenshots/11-journal-achievements-streak.jpg)

![Journal History](screenshots/12-journal-history.jpg)

### Emotion Analysis Dashboard

![Emotion Analysis Dashboard](screenshots/13-analysis-dashboard.jpg)

### 90 Days Emotion Overview

![90 Days Overview](screenshots/14-analysis-90-days.jpg)

### Login and Register

![Login Screen](screenshots/04-login-screen.jpg)

![Register Screen](screenshots/05-register-screen.jpg)

### Team Page

![Team Page](screenshots/15-team-page.jpg)

### Model Result

![Confusion Matrix](screenshots/00-confusion-matrix.jpg)

---

## Features

### Smart Arabic Journaling

* Write daily journal entries in Arabic
* Automatic detection of emotional cues from text
* Keyword-based emotion explanation
* Word count, star rating, and visualization of writing streaks
* Saved journal history for reviewing previous entries

### Emoji Mood Tracking

* Users select their mood each day
* Animated UI with visual mood indicators
* Mood selection contributes to emotion analysis
* Supports emotional states such as calm, happy, sad, angry, stressed, and tired

### Emotion Analysis Dashboard

* Weekly, monthly, and up to 90-day emotion distribution charts
* Top dominant emotions
* History of daily emotional states
* Visual mood trends to help users understand emotional patterns over time

### Daily Checklist

* Create, edit, and delete daily tasks
* Progress ring visualization
* Emoji-based task mood
* Modal alerts for validation and user feedback
* Helps users build simple daily routines

### Built-In Chatbot

* Simple supportive Arabic chatbot
* Responds to emotional cues such as: حزين، قلق، تعبان
* Provides gentle, supportive responses
* Designed to encourage reflection and emotional awareness

### Authentication

* Sign up, login, and password reset
* Remember me feature
* Browser-based localStorage for local testing
* Simple user flow for testing and demonstration

---

## Emotion Detection Approaches

Anah uses a dual emotion detection pipeline:

### 1. Rule-Based Lexicon Approach

* Custom Arabic emotion lexicon: `wne_lexicon_en.json`
* Removes diacritics and normalizes Arabic words
* Detects emotion-trigger words
* Uses fallback rules for common emotional expressions
* Provides keyword-based explanations for detected emotions

### 2. Machine Learning Model — Future Work

The project includes research and training work for a fine-tuned MARBERTv2 Arabic transformer model.

* MARBERTv2 is trained on 6 emotion classes:

  * Calm
  * Happy
  * Sad
  * Angry
  * Stressed
  * Tired
* Dataset includes synthetic Calm and Tired samples generated using LLM prompts
* Reported model performance:

  * Accuracy: 91.7%
  * Macro F1-score: 0.92
* Future work includes integrating the trained model directly into the web application

---

## Tech Stack

### Frontend

* HTML
* CSS
* JavaScript
* Animations and UI components
* Modal system for validations
* SVG progress visualization
* Responsive pastel-based interface design

### Processing Layer

* Pure JavaScript browser-based logic
* Emotion detection pipeline
* Lexicon loader
* Local mood and journal analysis
* Browser localStorage for local testing

### ML Training

* Python
* PyTorch
* Transformers
* MARBERTv2 fine-tuning
* Confusion matrix evaluation

---

## Project Structure

```text
Anah/
├── index.html
├── style.css
├── script.js
├── wne_lexicon_en.json
├── screenshots/
│   ├── 00-confusion-matrix.jpg
│   ├── 01-landing-page.jpg
│   ├── 06-home-dashboard.jpg
│   ├── 09-smart-assistant-chat.jpg
│   ├── 10-journal-page.jpg
│   ├── 13-analysis-dashboard.jpg
│   └── 15-team-page.jpg
└── README.md
```

---

## How to Run

1. Download or clone the project.
2. Open the project folder.
3. Run the website by opening `index.html` in your browser.
4. Start journaling, select your mood, add daily tasks, and view your emotional analysis.

---

## Notes

* The current web version runs locally in the browser.
* User data is stored in localStorage for testing purposes.
* The MARBERTv2 model is part of the future enhancement plan.
* The project is designed mainly for Arabic-speaking users.
