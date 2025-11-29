# 🚀 Crypto Price Tracker — Real-Time Crypto Dashboard  
A modern, glassmorphic, real-time cryptocurrency price tracker built using **React + Vite + Chart.js + CoinGecko API**.  
Includes **live price updates every 30 seconds**, **premium UI**, **sorting**, **search**, and a **7-day trend chart**.

---

## 🌟 Features

### ✅ Real-Time Crypto Tracking
- Live data from **CoinGecko API**
- Auto-refresh every **30 seconds**
- Smooth loading shimmer (skeleton UI)

### ✅ Modern Premium UI (Glassmorphism)
- Neon glow UI theme  
- Center-aligned layout  
- Animated crypto cards  
- Custom premium dropdown menu  

### ✅ Smart Search + Sorting
- Search cryptocurrencies instantly  
- Sort by:
  - Price (High → Low, Low → High)
  - Market Cap (High → Low, Low → High)
  - 24h Change (High → Low, Low → High)

### ✅ Beautiful Crypto Charts
- 7-day price trend using **Chart.js**
- Smooth curved line graph  
- Auto-scaling dataset  
- Dedicated chart page (React Router)

### ✅ Responsive & Fast
- Built with **Vite** (super fast build)
- Fully mobile responsive  
- Works on all browsers  

---


---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **React.js** | Component UI |
| **Vite** | Fast bundler |
| **Chart.js + react-chartjs-2** | Crypto chart |
| **CoinGecko API** | Live data |
| **React Router DOM** | Navigation |
| **CSS Glassmorphism** | Modern UI |
| **Netlify** | Deployment |

---

## 📦 Installation & Setup

### 🔹 Clone the repo
```sh
git clone https://github.com/amaan9467/crypto-price-tracker.git
cd crypto-price-tracker

🔹 Install dependencies
npm install

🔹 Run dev server
npm run dev

🔹 Build for production
npm run build

🔗 API Used

CoinGecko Free Crypto API
No API key required!
Endpoint used:

https://api.coingecko.com/api/v3/coins/markets?vs_currency=inr

🗂️ Folder Structure
src/
 ├── components/
 │     ├── Header.jsx
 │     ├── SearchBar.jsx
 │     ├── SortBar.jsx
 │     ├── CryptoCard.jsx
 │     ├── CryptoList.jsx
 │     ├── SkeletonCard.jsx
 │     └── ChartPage.jsx
 │
 ├── styles/
 │     ├── common.css
 │     ├── app.css
 │     ├── card.css
 │     └── skeleton.css
 │
 ├── App.jsx
 └── main.jsx

🌐 Deployment
Deploy on Netlify:

Build project

npm run build


Upload /dist folder to Netlify

Add _redirects file:

/*   /index.html   200


Done! 🚀

👨‍💻 Author

Amaan Hussain

GitHub: https://github.com/amaan9467

LinkedIn: https://www.linkedin.com/in/amaan-hussain-8413b2201/

⭐ Show Your Support!

If you like this project:
👉 Give it a ⭐ on GitHub
👉 Share it on LinkedIn
👉 Add it to your resume—this is a real-world fintech project!

📄 License

This project is open-source and free to use.


