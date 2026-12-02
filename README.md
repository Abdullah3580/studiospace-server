# StudioSpace Server

REST API for StudioSpace, a peer-to-peer creative studio rental platform.

## Tech Stack
- Node.js and Express
- MongoDB (Atlas)
- JWT stored in an HTTP-only cookie

## Features
- Studios: create, read, update and delete
- Bookings: create, list and cancel
- Protected routes return 401 without a valid token
- Double-booking is blocked with a 409 response

## Getting Started

1. Run `npm install`
2. Copy `.env.example` to `.env` and fill in the values
3. Run `npm start`

## Environment Variables
- MONGODB_URI
- JWT_SECRET
- CLIENT_URL
- PORT