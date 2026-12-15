# jQuery interactive demos

An event landing page built to practise jQuery and Bootstrap: a singer list that expands one item at a time, and a live countdown to the event date.

## What is in here

- `index.html` - the page: header, the expanding singer list, and the countdown block.
- `js/index.js` - the toggle and countdown logic, written by hand in jQuery.
- `js/jquery.min.js`, `js/bootstrap.bundle.min.js`, `css/`, `webfonts/`, `imgs/` - vendored libraries and assets.

## What it does

- Clicking a singer's name opens that row and closes the others.
- The countdown reads the event date and updates every second with `setInterval`.

## What it is not

A front-end exercise, not a production page. Nothing here is fetched from a server: the singer names are written into the HTML and the event date is a variable in `js/index.js`.

## Running it

Open `index.html`. Everything it needs is in the repository, so it works offline.
