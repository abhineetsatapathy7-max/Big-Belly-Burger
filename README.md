# Big Belly Burger Website

A simple, static restaurant website built with **HTML5 and CSS3**. The
project uses separate HTML pages and one shared stylesheet. It does not
require JavaScript, a package manager, or a build step.

## Project Structure

``` text
big-belly-burger/
├── index.html
├── about.html
├── menu.html
├── order.html
├── contact.html
└── css/
    └── style.css
```

## Pages

-   **Home (`index.html`)** --- landing page with the restaurant
    introduction and links to other pages.
-   **About (`about.html`)** --- restaurant story and key features.
-   **Menu (`menu.html`)** --- menu items, descriptions, prices, and
    links to the order page.
-   **Order (`order.html`)** --- customer order form.
-   **Contact (`contact.html`)** --- contact information and message
    form.

## Technologies

-   HTML5
-   CSS3
-   Google Fonts (`Bowlby One` and `Nunito`)

There is no JavaScript in this project.

## Run Locally

1.  Download and extract the project ZIP.
2.  Open the `big-belly-burger` folder.
3.  Double-click `index.html` to open the website in a browser.

You can also open the folder in Visual Studio Code and use the **Live
Server** extension if you prefer a local development server. A server is
not required for this static website.

## Customization

-   Update page content directly in the relevant `.html` file.
-   Change colors, typography, spacing, and responsive styles in
    `css/style.css`.
-   Replace the image URLs in the HTML files to use your own restaurant
    images.
-   Update the restaurant address, phone number, opening hours, menu
    items, and prices in the relevant HTML pages.

## Forms: Important Limitation

The order and contact forms use standard HTML controls and
browser-native validation (such as `required`, `type="email"`, and input
constraints).

**The forms are demonstration-only.** Since this project has no
JavaScript or backend, submitting a form does not store an order, send
an email, or transmit the entered information. To process submissions,
connect each form to a server-side endpoint or a suitable form-handling
service and configure its `action` and `method` attributes.

## Notes

-   Navigation uses relative links between the HTML pages.
-   All pages share `css/style.css`.
-   Google Fonts and the food images are loaded from external URLs, so
    an internet connection is needed for those external assets. The
    layout and text remain available offline.
