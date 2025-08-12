# Salzburg Smart City Services Map

An interactive web application that displays various smart city services across Salzburg, Austria. The application provides a user-friendly interface to explore and locate bicycle rental stations, EV charging points, recycling facilities, and public WiFi hotspots.

## Features

- Interactive map centered on Salzburg using OpenStreetMap
- Multiple service layers:
  - Bicycle Rental Stations
  - EV Charging Stations
  - Recycling Points
  - Public WiFi Hotspots
- Layer toggles for each service type
- Search functionality with filtering by service type
- Detailed popups with service information
- Responsive design for desktop and mobile devices
- Modern UI with smooth animations and transitions

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- Leaflet.js for interactive mapping
- Font Awesome for icons
- Google Fonts (Roboto and Montserrat)

## Project Structure

```
├── index.html          # Main HTML file
├── css/
│   └── style.css      # Main stylesheet
├── js/
│   ├── leaflet.js     # Leaflet library
│   └── main.js        # Main application logic
└── data/              # GeoJSON data files
    ├── Bicycle_rental.json
    ├── Bicycle_rental_features.json
    ├── Charging_stations.json
    ├── Charging_stations_features.geojson
    ├── Public_internet.geojson
    ├── Public_internet_features.geojson
    ├── Recycling.geojson
    └── recycling_features.json
```

## Getting Started

### Prerequisites

- Node.js and npm installed on your system
- A modern web browser (Chrome, Firefox, Safari, or Edge)

### Running the Project Locally

1. Clone or download this repository
2. Enter project directory:
   ```bash
   cd smart-city-salzburg/
   ```
3. Install dependencies:
   ```bash
   npm install -g serve
   ```
4. Start the development server:
   ```bash
   serve .
   ```
5. Open your web browser and navigate to `http://localhost:3000`

## OR

- Go to this link: https://n1hall.github.io/

---

### Using the Application

1. The map will load centered on Salzburg
2. Use the control panel on the left to:
   - Toggle different service layers
   - Search for specific locations
   - Filter services by type
3. Click on any marker to view detailed information about the service
4. Use the search box to find specific locations or services
5. Use the layer toggles to show/hide different types of services

## Data Sources

The application uses GeoJSON data files containing information about various smart city services in Salzburg. The data is stored in the `data/` directory and includes:

- Bicycle rental locations
- EV charging stations
- Recycling points
- Public WiFi hotspots

**Project Report**
**Target User**
The primary users of this map are individuals who either reside in or are visiting Salzburg. This includes a diverse group such as locals who wish to locate nearby services like recycling points or public WiFi hotspots. Tourists will find the map useful for discovering bicycle rentals or EV charging stations as they explore the city. Newcomers to Salzburg can use the map to quickly familiarize themselves with essential urban services. Additionally, environmentally conscious individuals will benefit from easily finding eco-friendly transport options, such as bicycles and electric vehicle chargers, as well as proper waste disposal facilities. Ultimately, the application aims to simplify the process for anyone in Salzburg to efficiently locate smart city services.

**Methodology**
The project was developed following a standard web development methodology. Initially, a planning phase was conducted to define the core features, identify the target users, and determine the necessary data. Following this, data collection and preparation involved gathering existing GeoJSON data for Salzburg's smart city services, which was then carefully organized into separate files for each specific service type. The front-end development phase involved several key steps: Leaflet.js was integrated to create the interactive map and display the GeoJSON data as markers. The user interface, including the control panel with layer toggles and search functionality, was built using HTML, CSS, and JavaScript. Modern UI design principles, incorporating smooth animations and transitions, were applied through CSS to enhance the user experience. Furthermore, responsiveness was a critical consideration, ensuring that both the map and the control panel adapt seamlessly to various screen sizes, from large desktop monitors to smaller mobile phones. Finally, thorough testing was performed to confirm that all features functioned correctly and that the map accurately displayed the data.

**Design Choices**
Several deliberate design choices were made to optimize the application's functionality and user experience. Leaflet.js was selected for its lightweight nature, ease of use, and robust community support, making it an ideal choice for creating interactive maps. OpenStreetMap was utilized as the base map layer due to its open-source nature and comprehensive geographical data for Salzburg. The GeoJSON format was chosen for data storage because of its simplicity and direct compatibility with Leaflet.js, which streamlines the process of loading and displaying spatial data. Layer toggles were implemented to provide users with direct control over which services are visible, thereby reducing visual clutter and enhancing usability. Search and filter functionalities were incorporated to enable users to quickly locate specific services or areas, significantly improving the map's practical utility. Responsive design was prioritized to ensure the application is accessible and user-friendly across all devices, ranging from large desktop screens to compact smartphone displays. Lastly, a modern UI was a key focus, emphasizing a clean design, intuitive navigation, and smooth visual effects to deliver a pleasant and efficient user experience.

**Color Choices**: The choice of blue and purple for the user interface was intentional. Blue is often associated with technology, reliability, and trust, which aligns well with the concept of "smart city" services. It also creates a sense of calm and professionalism. Purple, on the other hand, can represent innovation, creativity, and quality. Using these colors together helps to create a modern and inviting visual appeal, making the application feel both advanced and user-friendly. Additionally, the use of orange and green can further enhance the design. Orange often signifies energy, enthusiasm, and warmth, which can draw attention to interactive elements or important information. Green is commonly linked to nature, sustainability, and growth, making it a suitable choice for services related to environmental initiatives, such as recycling points or eco-friendly transport options. These colors, when used thoughtfully, provide good contrast with the map itself, ensuring that the interface elements stand out clearly and guide the user's eye effectively.

**Analysis**
The application successfully delivers an interactive map of smart city services within Salzburg. Its strengths include its ease of use, featuring a straightforward interface that allows users to quickly access information. The visual clarity is notable, with different service types clearly marked and informative popups providing useful details. The application's responsiveness ensures it functions effectively across various devices, which is particularly important for users on the go. Moreover, its scalability is a significant advantage, as adding new service types or updating existing data is relatively simple due to the well-structured GeoJSON format. However, the application also has certain limitations. A primary concern is data freshness, as the accuracy of the map is entirely dependent on the GeoJSON data files; if these files are not regularly updated, the information may become outdated. Additionally, the map requires an internet connection to load map tiles and data, limiting offline access. Furthermore, current user interaction is somewhat limited; while users can toggle layers and perform searches, there is no direct mechanism within the app to add new data or report issues.

**Potential Improvements**
Several enhancements could significantly improve the application. Integrating with live APIs, if available, for real-time data on bicycle rental availability, EV charger status (occupied or free), or WiFi network strength would provide more current and valuable information. Allowing user contributions, such as suggesting new locations or reporting incorrect data, perhaps through a simple submission form for review, could enhance data accuracy and community engagement. Integrating with a routing service, like OpenRouteService or Google Maps API, would enable users to receive directions to selected service points. Implementing user accounts or personalization features could allow users to save their favorite locations or customize their default visible layers. Expanding to include more smart city service types, such as smart parking, air quality sensor data, or public transport information, would broaden the application's utility. Finally, for very large datasets, performance optimization techniques like marker clustering could be employed to improve map loading speed and reduce visual clutter.

## License

This project is open source and available under the MIT License. 
