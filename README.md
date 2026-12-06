# Planeta

Eco-friendly travel site built at a hackathon: find sustainable hotels and estimate the carbon cost of a trip.

## Features

- Hotel search by country and city (case-insensitive match in MongoDB)
- Carbon footprint calculator for flight, train and car, using fixed per-km factors (0.254 / 0.041 / 0.12 kg CO₂)
- Sign-up and login with bcrypt-hashed passwords and server-side sessions
- Donation and partner pages

`hotelRag.js` holds an unfinished semantic search: hotels are embedded with OpenAI `text-embedding-ada-002`, ranked by cosine similarity, and summarised by a chat model. It is written but not connected to any route yet.

## Stack

Node.js, Express, EJS, MongoDB (Mongoose), OpenAI API

## Run

```sh
cp .env.example .env        # MONGODB_URI, OPENAI_API_KEY, SESSION_SECRET
npm install
node populateDatabase.js    # seed countries and cities
node insertHotels.js        # seed hotels
npm start                   # http://localhost:3000
```

## Known gaps

- The distance calculator page calls `/api/calculate-distance`, which is not implemented.
