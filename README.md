# character-pages

## API

https://rickandmortyapi.com/api/character?page=

## How paging works

- The ?page= tells the Rick and Morty API which group of characters to send back with each page showing up to 20 characters.
- The page variable keeps track of which page the user is viewing. When someone clicks Next, the variable increases by 1. When someone clicks Prev, it decreases by 1.
- let totalPages = Math.ceil(data.info.count / 20); The Prev button is disabled on page 1, and the Next button is disabled on page 42 so users cannot go past the beginning or end.

## Live site

https://github.com/MiquelleW/character-pages
