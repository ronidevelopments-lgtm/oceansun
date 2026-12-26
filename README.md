# Oceansun

A network for content creators and the people they work with: producers, music producers, managers, designers, editors, venues and brands.

Una red para creadores de contenido y quienes trabajan con ellos: productores, productores musicales, mánagers, diseñadores, editores, locales y marcas.

## Features / Funciones

- Landing page with a feature carousel, login form and guest entry ("Entrar sin cuenta")
- Feed of the people you follow (posts, events, credits, collaborations, reviews)
- Profiles with stage names, "works with", credits and reviews
- Discover page filtered by category, city, rating and "open to collaborate"
- Search by real name or stage name
- Events with date, venue, tickets, capacity and lineup
- Gigs board and collab requests
- Direct messages: inbox with unread badges, conversations, "Mensaje" button on profiles
- Spanish / English switch

## Run with Docker / Ejecutar con Docker

```bash
docker compose up -d --build
```

Then open / Luego abre http://localhost:8080

Without Compose / Sin Compose:

```bash
docker build -t oceansun .
```

```bash
docker run -d -p 8080:8080 --name oceansun oceansun
```

The image is `nginx:1.27-alpine` serving `public/` on port 8080, with a health check at `/healthz`.

## Run without Docker / Sin Docker

```bash
python3 -m http.server 8000 --directory public
```

Sample data only; changes are saved in the browser's localStorage. There is no backend yet.
