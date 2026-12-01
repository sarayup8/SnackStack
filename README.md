# SnackStack

SnackStack is a recipe discovery app that helps users quickly find meals. Users can shuffle through random recipes or search for specific dishes, view detailed ingredients and cooking instructions, and access YouTube video tutorials when available.

## Features

- **Random Recipe Generator:** Tap “Shuffle” to discover a new random meal.
- **Search Functionality:** Search for recipes by name and sort by category.
- **Detailed Recipe View:** View ingredients, measurements, and step-by-step cooking instructions.
- **Video Tutorials:** Access YouTube cooking tutorials when available.
- **Image Loading:** Uses `AsyncImage` to display recipe thumbnails.
- **Live API Integration:** Fetches real-time recipe data from TheMealDB.

## Screenshots

| Home Screen | Search Screen | Recipe Detail Screen |
| :---: | :---: | :---: |
| ![Home](SnackStack_images/home.png) | ![Search](SnackStack_images/search.png) | ![Recipe Detail](SnackStack_images/recipe-detail.png) |

## Tech Stack

- **Language:** Swift
- **Framework:** SwiftUI
- **Development Environment:** Xcode
- **API:** TheMealDB
- **Image Loading:** AsyncImage

## Getting Started

1. Clone this repository.
2. Open the project in Xcode.
3. Select an iOS simulator or physical device.
4. Build and run the application.

## Development Challenges

- TheMealDB API temporarily went down during development, so I used hardcoded mock data to keep the app functional and continue testing.

## Future Improvements

- Add the ability to save favorite recipes.
- Improve the overall UI/UX design.
- Expand filtering options by cuisine, ingredients, and category.
