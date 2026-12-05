# 🌤️ Weather Forecasting Dashboard

A clean, responsive real-time weather dashboard built with **HTML5**, **CSS3**, and **Vanilla JavaScript**, powered by the **OpenWeatherMap API**. Users can search weather conditions for any city worldwide or fetch forecasts automatically using their current browser geolocation.

🔗 **Live Demo:** [https://wether-tracker.onrender.com/](https://wether-tracker.onrender.com/)  
💻 **Repository:** [https://github.com/san7499/wether](https://github.com/san7499/wether)

---

## ✨ Key Features

- **City-Based Weather Search:** Instant lookup of real-time weather metrics for any city globally.
- **One-Click Geolocation Support:** Uses the browser Geolocation API (`navigator.geolocation`) to detect the user's coordinates and display local weather conditions.
- **Real-Time Meteorological Metrics:** Displays current temperature (`°C`), humidity (`%`), wind speed (`m/s`), and weather conditions.
- **Responsive Mobile-First UI:** Styled with clean CSS gradients and adaptive layouts for desktop, tablet, and mobile viewports.
- **Error Handling:** Graceful alerts for invalid city names, empty inputs, or denied location permissions.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+ `fetch` / `async-await`)
- **External API:** [OpenWeatherMap Current Weather API](https://openweathermap.org/current)
- **Hosting:** Render Static Site

---

## 📂 Project Structure

```text
wether/
├── index.html      # Main dashboard layout and search controls
├── style.css       # Responsive styling and gradient card UI
├── script.js       # OpenWeather API calls, geolocation logic, and DOM updates
└── README.md       # Project documentation
