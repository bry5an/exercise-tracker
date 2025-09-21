# Workout Tracker (local)

Simple static workout tracker that stores checkbox state in browser localStorage.

How to use
- Open `index.html` directly in your browser (file://) OR serve from project root with a simple HTTP server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Notes
- Checkbox state is saved automatically to localStorage when you check/uncheck boxes and when you click "Save Progress".
- To clear saved state open DevTools → Application → Local Storage and delete the `workout-tracker-state-v1` key, or run `localStorage.clear()` in console.
- To host for free, push this repo to GitHub and enable GitHub Pages (it serves static sites directly).

Extending the tracker
- Replace the `exercises` array in `js/app.js` with your full list. Ensure each checkbox has a unique id (recommend: `{exercise-id}-d{dayIndex}`).

Data-driven and hosting notes
- The app will look for `data/exercises.json` (included) to build the tracker. That makes the site data-driven and easy to update without changing JS.
- Export/Import: use the "Export JSON" button to download a snapshot (includes exercises + saved state). Use the Import control to restore from an exported file.
- Reset: clears saved state from localStorage and re-renders the page.

Hosting
- This is a static app — no build required. Push to GitHub and enable GitHub Pages, or serve the folder via any static host.

# Workout Tracker Local

## Overview
The Workout Tracker is a simple web application designed to help users track their workouts. It allows users to check off completed exercises and saves the state of checked boxes using local storage, ensuring that progress is retained even after closing the page.

## Project Structure
```
workout-tracker-local
├── index.html          # Main HTML document for the workout tracker
├── css
│   └── styles.css     # Styles for the workout tracker
├── js
│   └── app.js         # JavaScript functionality for the tracker
├── data
│   └── exercises.json  # JSON data for exercises
├── .gitignore          # Files and directories to ignore in Git
├── README.md           # Documentation for the project
└── LICENSE             # Licensing information
```

## Setup Instructions
1. **Clone the Repository**
   - Use the following command to clone the repository:
     ```
     git clone <repository-url>
     ```

2. **Navigate to the Project Directory**
   - Change into the project directory:
     ```
     cd workout-tracker-local
     ```

3. **Open the Project**
   - Open `index.html` in your web browser to view the workout tracker.

## Usage
- Check off exercises as you complete them.
- The state of checked boxes will be saved automatically using local storage.
- Refreshing or closing the page will not affect your progress.

## Hosting
You can host this project for free using platforms like GitHub Pages or Netlify. Simply push your code to a GitHub repository and follow the respective platform's instructions to deploy your site.

## License
This project is licensed under the MIT License. See the LICENSE file for more details.