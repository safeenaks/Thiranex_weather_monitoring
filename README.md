# 🌦 Pastel Weather Dashboard

A modern **Weather Monitoring System** built using **HTML, CSS, and JavaScript** with a beautiful pastel gradient UI, glassmorphism effects, floating animated blobs, and real-time weather data using the **Open-Meteo API**.

---

## ✨ Features

* 🌈 Animated pastel gradient background
* 💎 Glassmorphism UI design
* ☁ Floating 3D pastel blobs
* 🔍 Search weather by city name
* 🌡 Real-time temperature data
* 🌬 Wind speed information
* 📍 Latitude display
* ⚡ Async JavaScript using `fetch()` and `async/await`
* ❌ Error handling for invalid cities or network issues
* 📱 Fully responsive layout

---

## 🛠 Technologies Used

* **HTML5**
* **CSS3**
* **JavaScript (ES6)**
* **Open-Meteo Weather API**
* **Open-Meteo Geocoding API**

---

## 📂 Project Structure

```bash
📁 weather-dashboard
│── index.html
│── README.md
```

---

## 🚀 How to Run

1. Download or clone the repository

```bash
git clone https://github.com/your-username/weather-dashboard.git
```

2. Open the project folder

3. Run the `index.html` file in your browser

---

## 🌐 APIs Used

### 📍 Geocoding API

Converts city names into coordinates.

```bash
https://geocoding-api.open-meteo.com/v1/search
```

### ☁ Weather API

Fetches real-time weather details.

```bash
https://api.open-meteo.com/v1/forecast
```

---

## ⚙ Core Functionalities

### 1️⃣ Search City

Users can enter a city name to fetch weather information.

```javascript
getWeather()
```

---

### 2️⃣ Fetch Coordinates

Uses Open-Meteo Geocoding API.

```javascript
getCoordinates(city)
```

---

### 3️⃣ Fetch Weather Data

Retrieves current weather details using latitude and longitude.

```javascript
getWeatherData(lat, lon)
```

---

## 🎨 UI Highlights

* Soft pastel gradient animations
* Glassmorphism cards
* Floating blur blobs
* Smooth hover effects
* Minimal modern aesthetic

---

## 📱 Responsive Design

The dashboard is optimized for:

* 💻 Desktop
* 📱 Mobile
* 📟 Tablet

---

## ❌ Error Handling

The application handles:

* Empty city input
* Invalid city names
* API failures
* Network errors

Example:

```javascript
if (!city) {
   showMessage("Enter a city name", "error");
}
```

---

## 🔮 Future Improvements

* 🌦 Weather icons
* 📅 7-day forecast
* 🌍 Auto-detect current location
* 🌙 Dark/Light mode toggle
* 💧 Real humidity support
* ⏰ Live date & time
* 📊 Weather charts

---

## 📸 Preview

```text
Pastel Gradient Background
Glassmorphism Weather Card
Animated Floating Blobs
Real-Time Weather Monitoring
```

---

## 👩‍💻 Author

Developed by **Techno Girl**

---

## 📜 License

This project is open-source and free to use for learning purposes.
