# ☀️ Easy Weather

A simple, clean weather dashboard that fetches real-time weather data using the OpenWeatherMap API. Built with vanilla HTML, CSS, and JavaScript.

## 🚀 Live Demo
*(If you deploy it somewhere, put the link here! Otherwise, delete this section.)*

## ✨ Features
- Search for any city in the world
- Displays temperature (°C), humidity, and weather conditions
- Dynamic weather emojis (☀️, 🌧️, ❄️, etc.)
- Responsive card layout

## 🛠️ How to run this project locally

Follow these steps to get the app running on your own machine:

### 1. Prerequisites
- A modern web browser (Chrome, Firefox, Edge, etc.)
- A free API key from [OpenWeatherMap](https://openweathermap.org/api) (sign up, it takes 2 minutes!)

### 2. Clone the repository
```bash
git clone https://github.com/matin644/Get-weather-.git
cd Get-weather-

Add your API key – Open index.js in a text editor and look for a placeholder like API_KEY or your_api_key_here. Replace it with the key you got from OpenWeatherMap. Without this, the weather search won't work.

Open the app – Double-click index.html (or right-click → Open with → your browser). That's it.

One caveat: some browsers block API requests from pages opened via file://. If the search doesn't return results, run a tiny local server from the project folder instead, e.g.:

text
python -m http.server 8000
then visit http://localhost:8000 in your browser.
