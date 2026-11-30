# character-pages

## API

https://rickandmortyapi.com/api/character?page=

## How paging works

- Page says which page to send;
- It adds 1 to page
- let totalPages = Math.ceil(data.info.count / 20); We disable the buttons when page reaches a certain number.

## Live site
https://github.com/MiquelleW/character-pages