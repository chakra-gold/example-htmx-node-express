# A example of how to use HTMX with Node and Express to use 4 simultaneous APIs in real time

It shows how to create a web application that allows users to view quotes from the Lord of the Rings movie, prompts to create images and more.

Online demo: https://htmx.dataflix.app

## Recap (2023)

- **27/09/2023**: repository created with the Express server and the HTMX page.
- **28/09/2023**: improvements and fixes, then the README with the online demo link.
- **Status**: inactive, no commits since 28/09/2023.

## What is HTMX?

htmx is the HTML extension syntax that replaces JavaScript with simple markup. It could change the course of web development.

htmx gives you access to AJAX, CSS Transitions, WebSockets and Server Sent Events directly in HTML, using attributes, so you can build modern user interfaces with the simplicity and power of hypertext

htmx is small (~14k min.gz’d), dependency-free, extendable, IE11 compatible & has reduced code base sizes by 67% when compared with react

## Recommendations
The [book](https://www.amazon.com/Hypermedia-Systems-Carson-Gross-ebook/dp/B0CC315VJK) Hypermedia Systems: a book on how to build Hypermedia-Driven Applications using htmx & more: https://www.amazon.com/Hypermedia-Systems-Carson-Gross-ebook/dp/B0CC315VJK 

![Hypermedia Systems](https://htmx.org/img/hypermedia-systems.png)

## Why did I use ExpressJS?

ExpressJS is a NodeJS library that provides a framework for creating RESTful web applications. It is easy to use and offers a wide range of features, including support for middleware, routing, and authentication.

## Requirements

To run this example, you will need to have NodeJS and npm installed. Use Node 18 or newer: the `/color` route
calls the global `fetch`.

* NodeJS: https://nodejs.org/

## How to run the example

Once you have NodeJS and npm installed, you can run the example by following these steps:

1. Clone the repository
2. $ cd /path
3. $ npm install
4. $ npm start (or node index.js)
5. open http://localhost:3000

## Routes

The server (`index.js`, port 3000) serves `public/` and these routes, which the page polls with `hx-get` and
`hx-trigger`:

| Route          | Returns                                         | Page refresh |
| -------------- | ----------------------------------------------- | ------------ |
| `/date`        | current date and time                           | every 1 s    |
| `/lotr`        | random Lord of the Rings quote                  | every 20 s   |
| `/prompt`      | random prompt for AI image generation           | every 5 s    |
| `/color`       | random color from the Colr API                  | every 5 s    |
| `/new-content` | random spelling of Spinoza's name               | on click     |

## Stack

Node.js · Express 4 · `cors` · HTMX (in `public/index.html`) · `random-lotr-movie-quote` · `promptmaker`.

### Quotes from the Lord of the Rings movie

The example uses the [random-lotr-movie-quote](https://www.npmjs.com/package/random-lotr-movie-quote) API to get a list of quotes from the Lord of the Rings movie.

### Prompts to create images

The example uses the [promptmaker](https://github.com/zeke/promptmaker) API to get a list of random prompts.

### Colors

I used the wonderful API from [Colr](https://www.colr.org/api.html)

## Thanks

https://www.colr.org

https://github.com/zeke/promptmaker [@zeke](https://github.com/zeke/)

https://www.npmjs.com/package/random-lotr-movie-quote [@gitfrosh](https://github.com/gitfrosh)

https://htmx.org

https://hypermedia.systems

https://karmas.digital [@diogo-karma](https://twitter.com/davividadiva)

