# 🌤️ Weather App

A responsive and visually appealing **Weather Application** built using **HTML, CSS, and JavaScript**. This app allows users to search for any city and view real-time weather conditions using a public API.

---

## 📌 Project Details

* **Project Title:** Weather App
* **Technologies Used:** HTML, CSS, JavaScript
* **Difficulty Level:** Hard

---

## 🎯 Objective

The goal of this project is to develop a web-based weather application where users can:

* Enter a city name
* Fetch real-time weather data
* View temperature, weather condition, humidity, wind speed, and forecast

---

## 🚀 Features

* 🔍 Search weather by city name
* 🌡️ Displays temperature in Celsius
* ☁️ Weather condition (Cloudy, Rainy, Sunny, etc.)
* 💧 Humidity level
* 🌬️ Wind speed
* 📅 Current date display
* 📊 5-day weather forecast
* ❌ Error handling for invalid city names
* 🎨 Modern UI with glassmorphism design
* 📱 Fully responsive layout

---

## 📁 Project Structure

```
Weather-App/
│
├── index.html
├── style.css
├── script.js
│
├── assests/
│   ├── bg.jpg
│   ├── weather/
│   │   ├── clouds.svg
│   │   ├── rain.svg
│   │   ├── clear.svg
│   │   └── ...
│   ├── message/
│   │   ├── search-city.png
│   │   └── not-found.png
│
└── README.md
```

---

## ▶️ How to Run the Application

### 🔹 Option 1: Run Locally

1. Download or extract the project ZIP
2. Open the project folder
3. Double-click `index.html`
   OR
   Right-click → Open with browser

---

### 🔹 Option 2: VS Code Live Server

1. Open project in VS Code
2. Install **Live Server Extension**
3. Right-click `index.html`
4. Click **"Open with Live Server"**

---

## 🔑 API Integration

This app uses the **OpenWeatherMap API**:

* API Endpoint:

```
https://api.openweathermap.org/data/2.5/weather
https://api.openweathermap.org/data/2.5/forecast
```

* Example usage in code:

```js
const apiKey = 'YOUR_API_KEY';
```

⚠️ Replace the API key with your own if needed.

---

## ⚙️ How It Works

* User enters a city name
* JavaScript fetches weather data using `fetch()`
* Data is processed and displayed dynamically
* Forecast is filtered for daily data (12:00 PM entries)

---

## ❗ Error Handling

* If city is not found → "Not Found" section is displayed
* Empty input is ignored
* API errors are handled gracefully

---

## 🎨 UI Highlights

* Glassmorphism design using:

  * `backdrop-filter`
  * Transparent layers
* Smooth hover effects
* Scrollable forecast section
* Clean and minimal layout

---

## 🧠 Future Enhancements

* 🌍 Auto location detection (Geolocation API)
* 🌡️ Toggle Celsius ↔ Fahrenheit
* 🌙 Dark/Light mode
* 📊 Hourly forecast
* 🔔 Weather alerts

---

## 🛠️ Technologies Used

* HTML5
* CSS3
* JavaScript (ES6)
* OpenWeatherMap API

---

### Screenshot 

1. When the application is opened, the initial screen appears as shown below:

![alt text](image.png)

2. Enter the name of a city in the search field and click the search button. The weather details for the selected city will then be displayed below:

![alt text](image-1.png)

---

## 🙌 Author

**Satarupa Mitra**

---

### GitHub:

https://github.com/satamitra2000-cmyk/Weather-App
