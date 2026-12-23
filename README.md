# ECOLOOP — Smart Reuse & Exchange Platform

A responsive front-end prototype built with **HTML, CSS and vanilla JavaScript**. EcoLoop helps a local community list useful pre-loved items, discover items nearby, send requests and understand the value of reuse.

## Run locally
1. Extract the ZIP file.
2. Open `index.html` in a modern browser.
3. For the best local development experience, open the folder in VS Code and use the Live Server extension.

No build tools or package installation are required.

## Project structure
```text
ECOLOOP/
├── index.html
├── README.md
└── assets/
    ├── css/
    │   └── styles.css
    └── js/
        ├── data.js
        └── app.js
```

## Features in this prototype
- Responsive dashboard layout with mobile navigation
- Discover listings with category filters, search and sorting
- Item detail modal and save/favourite interaction
- Create and publish a listing (in-memory demo state)
- My Listings, Requests and My Impact views
- Responsive cards, empty states, toast notifications and accessible labels

## Important prototype notes
- Listings and requests are held in browser memory only. Refreshing the page resets demo-created data.
- Login, real-time chat, cloud database, image uploads, maps and verified environmental calculations are not connected.
- The community statistics and impact values shown are illustrative demo figures. Do not present them as measured outcomes.
- The listing form accepts an image URL; it does not upload files.
- Use safe public handover locations and do not publish private phone numbers or home addresses.

## Suggested next development phase
1. Add Firebase Authentication.
2. Store users, listings and requests in Firestore.
3. Add Firebase Storage for item photos.
4. Add moderation/reporting and item safety rules.
5. Add location consent and a map only after backend validation.
6. Measure environmental impact with a transparent methodology and label estimates clearly.

## Suggested project description
**EcoLoop — A Community-Based Reuse and Exchange Platform**

EcoLoop is a digital platform that encourages a circular economy by helping people pass on usable items they no longer need. Community members can publish listings, discover useful pre-owned goods, and request items from nearby people. By supporting reuse and extending product life, the platform aims to reduce avoidable waste and promote responsible consumption.

For an IGEN GREENDAY submission, connect the software demonstration to a real, documented reuse activity. Confirm the activity category and evidence requirements in the official Green Action Guide before submitting.
