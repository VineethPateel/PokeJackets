# PokeJackets

A full-stack Pokémon trading-card marketplace. Users collect cards, buy from a rotating daily shop, list cards for sale, trade with friends, and generate custom cards with Google's Gemini. Built by a five-person team for Georgia Tech's CS 2340 (Spring 2025).

**Stack:** Django REST Framework · React (Vite) · SQLite · Pokémon TCG API · Google Gemini

## Features

- **Accounts:** registration, login, and token authentication, with a virtual currency balance per user
- **Card browsing:** search and view stats for real cards, pulled from the [Pokémon TCG API](https://pokemontcg.io/)
- **Collection:** keep the cards you own, and sell or remove them
- **Daily shop:** a rotating set of cards available to buy each day
- **Marketplace:** list cards for sale, buy other users' listings, and cancel your own
- **Friends and trading:** send friend requests, propose card-for-card trades, accept or decline them, and complete the swap
- **AI card generation:** describe a Pokémon (name, type, rarity, art style) and Gemini generates a custom card, priced by rarity, which you can save to your collection

## Architecture

```
client/   React + Vite single-page app (pages: Home, Collection, Daily Shop,
          Marketplace, Trading, AI Generation, Stats, Login/Register)
server/   Django project, one app per feature:
            users/         registration, login, profile, balance
            pokemon/       card data and user collections
            shop/          daily shop
            marketplace/   listings and wallets
            trading/       friend requests and trades
            aigeneration/  Gemini-powered card generation
```

The React client talks to the Django REST API over token-authenticated JSON endpoints.

## Running locally

**Backend** (port 8000)

```bash
cd server
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
export SECRET_KEY=<any-random-string>
export API_KEY=<pokemontcg.io API key>
export GEMINI_API_KEY=<Google AI Studio key>
python manage.py migrate
python manage.py runserver
```

**Frontend** (port 5173)

```bash
cd client
npm install
npm run dev
```

The client currently points at `http://localhost:8000`.

## My contributions

I built the friends and trading system end to end: the friend-request and trade models, REST endpoints (request, accept, list friends, create, respond to, and complete trades, including the card swap), and the Trading page UI. I also worked on the backend settings and the deployment setup.

## Team

Built by a team of five. The full contributor list is on the original repository, [tahasecond/PokeJackets](https://github.com/tahasecond/PokeJackets).
