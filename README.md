# Mapty

Mapty is a responsive workout tracker built with vanilla JavaScript, the Leaflet mapping library, and Object-Oriented Programming (OOP). The app lets users mark running or cycling workouts directly on a map, save them in local storage, and view their saved activities in a sidebar.

## Features

- Interactive map powered by Leaflet
- Add running or cycling workouts by clicking on the map
- Track distance, duration, cadence, and elevation gain
- View workout details instantly in the sidebar
- Persist workouts in the browser with local storage
- Responsive layout for desktop, tablet, and mobile screens

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- Leaflet.js
- Local Storage API

## How It Works

1. Open the app in your browser.
2. Allow location access so the map can center on your current position.
3. Click anywhere on the map to open the workout form.
4. Choose a workout type, enter your details, and submit the form.
5. Your workout will be displayed on the map and saved for future visits.

## Project Structure

- index.html: Main page structure
- style.css: Responsive styling and layout rules
- script.js: Application logic using classes and Leaflet

## Running the Project

Because the app uses browser geolocation, it is best to open it through a local development server such as Live Server or a simple Python server.

Example:

```bash
python -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Notes

This project is a front-end exercise focused on interactive mapping, class-based JavaScript, and responsive UI design.
