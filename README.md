# Car Rental System

## Features
- User registration and authentication
- Car browsing and searching
- Booking management
- Payment processing
- Admin dashboard for managing cars and bookings

## Tech Stack
- Frontend: React
- Backend: Node.js with Express.js
- Database: MongoDB
- Authentication: JWT
- Deployment: Heroku/AWS

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/starter-hacker/car-rental-system.git
   cd car-rental-system
   ```
2. Install dependencies:
   ```bash
   npm install
   ```

## Setup
1. Create a `.env` file in the root directory and add your environment variables:
   ```plaintext
   MONGODB_URI=your_mongo_database_uri
   JWT_SECRET=your_jwt_secret
   ```
2. Run the application:
   ```bash
   npm start
   ```

## API Endpoints
- `POST /api/users/register`: Register a new user
- `POST /api/users/login`: Authenticate user and return a token
- `GET /api/cars`: Retrieve a list of available cars
- `POST /api/bookings`: Create a new booking
- `GET /api/bookings/:id`: Retrieve a specific booking

## Deployment Instructions
1. Make sure you have the build ready:
   ```bash
   npm run build
   ```
2. Deploy to Heroku:
   ```bash
   heroku create
   git push heroku main
   ```

## Current Date and Time
- 2026-04-17 13:30:16 UTC
