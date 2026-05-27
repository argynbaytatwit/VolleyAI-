# VolleyAI


An AI-powered volleyball performance companion and video analysis tool built inside **Google AI Studio**. `volleyAI` leverages the multimodal capabilities of the Gemini API to analyze match footage, break down technical mechanics, and track player statistics to automate high-level sports analytics.

---

## 🚀 Features

* **Multimodal Video Analysis:** Upload volleyball match or training footage directly to the Gemini-powered engine to detect skill execution (serves, passes, attacks, blocks).
* **Automated Box Score Generation:** Extracts player actions and rotations to compile automated statistical sheets and performance trends.
* **Biomechanical Feedback:** Provides intelligent, natural-language coaching insights on player form, approach tracking, and positioning.
* **Interactive Chat Assistant:** A dedicated chat interface allowing coaches and players to ask specific questions about an uploaded match (e.g., *"Show me all out-of-system plays from Set 2"*).

---

## 🛠️ Tech Stack & Architecture

This application was engineered and generated using **Google AI Studio's Full-Stack Build Runtime**:

* **Frontend:** React (SPA) with Tailwind CSS for a clean, responsive analytics dashboard.
* **Backend Runtime:** Node.js server handling file processing and session state.
* **AI Engine:** Google Gemini API (`gemini-2.5-flash` for high-speed video/stat processing or `gemini-2.5-pro` for deep tactical reasoning).
* **Database & Auth:** Firebase Firestore (for persistent match history) and Firebase Authentication (*Sign in with Google*).

---

## 📦 Local Deployment & Development

Since this project is configured for Google AI Studio, you can run it locally or deploy it directly to Google Cloud Run.

### Prerequisites
* Node.js (v18 or higher)
* A Google AI Studio API Key (configured via secrets)

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/volleyAI.git](https://github.com/yourusername/volleyAI.git)
   cd volleyAI
