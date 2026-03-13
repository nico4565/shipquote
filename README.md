ShipQuote — Static Luggage Shipping Website
===========================================

A static marketing site built to practice core frontend skills using HTML, CSS, and vanilla JS. Users can request luggage shipping quotes via a multi-step form that sends submissions through Formspree. No backend, database, or frameworks are used.

Features
--------

*   Static site: no server logic; pages are plain HTML files.
    
*   Multi-step quote form: collects route, luggage, and contents.
    
*   Responsive design: mobile-first, works on all devices.
    
*   Accessible: semantic HTML, ARIA labels, smooth UX.
    

Tech Stack
----------

*   HTML — structure and content
    
*   CSS — layout, design, variables for colors, spacing, typography
    
*   JavaScript — interactivity and form logic
    
*   Formspree — email delivery for form submissions
    
*   Netlify — static hosting and deployment
    

Folder Structure
----------------

```text
shipquote/
├── index.html
├── quote.html
├── faq.html
├── contact.html
├── legal.html
├── css/
├── js/
└── assets/images/
```

CSS and JS are modular: reset, variables, layout, components, and page-specific files for maintainability.

Setup
-----

1.  Clone the repo:git clone [https://github.com/nico4565/shipquote.git](https://github.com/nico4565/shipquote.git)cd shipquote
    
2.  Start a local server:
    

*   VS Code: Live Server extension (recommended)
    
*   Python: python3 -m http.server 8080
    
*   Node.js: npx serve .
    

1.  Open your browser at [http://localhost:8080](http://localhost:8080)
    

Next Steps
----------

*   Rebuild using Vue for component-based structure
    
*   Add a backend for automation: registration, quote evaluation, luggage tracking, and Stripe payments
    

**Note:** This project is intentionally kept simple to focus on frontend fundamentals, without frameworks or build tools.