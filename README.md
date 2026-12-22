# Novaya Moda

[Visit the website](https://novayamodastore.ru/) · [Explore collection channels](https://novayamodastore.ru/collection)

Novaya Moda (Новая Мода) is a women's fashion store in Novosibirsk, Russia. The store carries clothing, footwear, and accessories from Turkey.

Visitors can browse looks, find directions to the store, and contact the team through MAX or VK to ask about availability or place an order.

## Website

This repository contains the static files published through GitHub Pages. The website is built with React, TypeScript, and Vite.

- `index.html` and `collection.html` are the entry points for the home and collection pages.
- `assets/`, `images/`, and `videos/` contain the compiled scripts, styles, and media.
- `CNAME` connects the site to `novayamodastore.ru`.

## Local preview

With Python 3 installed, run the following command from the repository root.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the home page](http://127.0.0.1:8000/) or [the collection page](http://127.0.0.1:8000/collection.html). No build step is required.
