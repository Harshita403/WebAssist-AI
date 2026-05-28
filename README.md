# WebAssist AI

WebAssist AI is a voice-enabled AI assistant built using the MERN stack, Gemini API, and Web Speech API. The application allows users to interact with an AI assistant using voice commands, navigate across multiple website routes, and access premium AI features through a subscription system.

## Features

* Real-time voice-to-text interaction using Web Speech API
* AI-powered responses using Gemini API
* Voice-based navigation across 5+ routes
* Secure authentication using Firebase Google OAuth
* JWT authentication with HTTP-only cookies
* Razorpay payment gateway integration
* Free and Pro subscription model
* Responsive UI with multiple themes:

  * Dark
  * Light
  * Glass
  * Neon

## Tech Stack

### Frontend

* React.js
* Tailwind CSS

### Backend

* Node.js
* Express.js

### Database

* MongoDB

### Authentication

* Firebase Google OAuth
* JWT

### APIs & Services

* Gemini API
* Razorpay

## Project Workflow

1. User gives voice input through the browser.
2. Web Speech API converts speech into text.
3. Gemini API processes the user query and generates responses.
4. Voice commands are used for route navigation.
5. Backend manages authentication, subscriptions, and payments.
6. Razorpay handles premium plan purchases securely.

## Installation

### Clone the Repository

```bash id="tw8j6p"
git clone https://github.com/Harshita403/WebAssist-AI.git
```

### Backend Setup

```bash id="suxzpo"
cd backend
npm install
npm run dev
```

### Frontend Setup

```bash id="3bbm8s"
cd frontend
npm install
npm run dev
```

## Environment Variables

Create a `.env` file inside the backend folder:

```env id="yzlrk8"
MONGODB_URL=your_mongodb_url
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
RAZORPAY_KEY_ID=your_key
RAZORPAY_SECRET=your_secret
FIREBASE_API_KEY=your_firebase_key
```

## Subscription Plans

* Free Plan – Limited AI messages
* Pro Plan – Unlimited access for 3 months

## Author

Harshita Tyagi

GitHub:
https://github.com/Harshita403

LinkedIn:
https://www.linkedin.com/in/harshita-tyagi-0b8a1b342
