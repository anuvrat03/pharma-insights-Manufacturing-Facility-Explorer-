# Pharma Insight Explorer 🌍💊

Welcome to **Pharma Insight Explorer**, an interactive web application designed to enlighten intellectuals with daily insights on scientific heritage, pharmaceutical facts, and live satellite views of global Pharmaceutical Manufacturing Facilities (API & Formulation).

This project is built as a lightweight, fully mobile-friendly static website hosted on GitHub Pages.

## ✨ Features

*   **🗺️ Interactive Satellite Maps:** Users can search for any pharmaceutical manufacturing facility in the world (e.g., "Sun Pharma Mumbai" or "Pfizer API Facility"). The map automatically loads a satellite view of the location without requiring expensive map API keys.
*   **🧠 AI-Generated Insights:** Powered by the **OpenRouter API**, the application acts as an intelligent guide. When a facility is searched, the AI generates a concise, intellectual summary of the facility, highlighting whether it focuses on API (Active Pharmaceutical Ingredients) or Formulation.
*   **📱 Mobile-Optimized:** The UI is designed to be clean, responsive, and fully operable from a smartphone.

## 🛠️ Tech Stack

*   **Frontend:** HTML5, CSS3, Vanilla JavaScript
*   **Mapping:** Google Maps Embed (Free standard format, no API key required)
*   **Artificial Intelligence:** OpenRouter API (utilizing free tier models via `openrouter/free`)
*   **Hosting:** GitHub Pages

## 🚀 How to Use

1.  Open the live website (replace this text with your GitHub Pages link, e.g., `https://yourusername.github.io/pharma-insight/`).
2.  Type the name of a pharmaceutical company or facility into the search bar (e.g., "Dr. Reddy's Hyderabad").
3.  Click **Explore**.
4.  The map will zoom into the satellite view of the facility.
5.  Scroll down to read the AI-generated insight about that specific facility.

## 🔒 Security & API Keys (Important Note)

This project uses a client-side implementation to call the OpenRouter API. 

**⚠️ Warning:** Because this is a static site, the OpenRouter API key is visible in the website's source code. 
*   **For Personal/Learning Use:** This is acceptable.
*   **For Public Deployment:** You must go to your OpenRouter dashboard and set up **Domain Restrictions** so your key only works when called from your specific GitHub Pages URL. Never share your API key publicly.

## 🔮 Future Roadmap

*   [ ] Add a "Daily Scientific Heritage" section that automatically fetches a historical science fact every day.
*   [ ] Implement a database of pre-approved facilities to ensure map accuracy.
*   [ ] Add a "Dark Mode" for better readability.

## 🤝 Contributing

This is a personal learning project, but suggestions and feedback are always welcome! Feel free to open an issue if you have ideas for improvement.

---
*Built with curiosity and a smartphone.*
