# 🌦️ SkySense Weather Project

<p align="center">
  <img src="https://img.shields.io/badge/HTML-Structure-orange?style=for-the-badge&logo=html5" />
  <img src="https://img.shields.io/badge/CSS-Styling-blue?style=for-the-badge&logo=css3" />
  <img src="https://img.shields.io/badge/JavaScript-Logic-yellow?style=for-the-badge&logo=javascript" />
  <img src="https://img.shields.io/badge/API-Weather-green?style=for-the-badge&logo=cloud" />
  <img src="https://img.shields.io/badge/Deployed-Vercel-black?style=for-the-badge&logo=vercel" />
</p>

---

A lightweight and interactive weather application that provides real-time weather updates for any city 🌍  
Built to demonstrate API integration, dynamic UI updates, and responsive web design.

---

## 🚀 Live Demo  
🔗 https://skysenseweatherproject.vercel.app  

---

## ✨ Features  

- 🌍 Search weather by city  
- 🌡️ Real-time temperature & conditions  
- 💧 Humidity and wind data  
- ⚡ Fast API response  
- 🎨 Clean UI  

---

## 🛠️ Tech Stack  

- 🧱 HTML  
- 🎨 CSS  
- ⚙️ JavaScript  
- ☁️ Vercel  

---

## 🌐 Weather API  

This project uses a weather API to fetch real-time data.

### Example API:

- OpenWeatherMap API  
- Endpoint:
```
https://api.openweathermap.org/data/2.5/weather?q={city}&appid={API_KEY}&units=metric
```

### Example Response:

```json
{
  "name": "Delhi",
  "main": {
    "temp": 30,
    "humidity": 60
  },
  "weather": [
    {
      "main": "Clear"
    }
  ]
}
```

---

## 📁 Project Structure  

```
skysense_weather_project/
│
├── index.html
├── style.css
├── script.js
└── assets/
```

---

## ▶️ Run Locally  

```bash
git clone https://github.com/beingkunth-source/skysense_weather_project.git
cd skysense_weather_project
```

Open:

```
index.html
```

---

## 🧠 What I Learned  

- API integration in JavaScript  
- Fetching and handling JSON data  
- DOM manipulation  
- Responsive UI design  

---

## ⚠️ Limitations  

- No backend (API key exposed)  
- Only current weather  
- No user login  

---

## 🔮 Future Improvements  

- 📍 Auto location detection  
- 🌙 Dark mode  
- 📊 Weather forecast  
- 🔐 Backend for API security  
- 📱 Better UI  

---

## ⭐ Support  

If you like this project, give it a ⭐
