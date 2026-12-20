# 🌱 CropIQ – Smart Crop Advisory System

An AI-powered agricultural advisory platform designed to help farmers make informed decisions about crop selection, plant health, fertilizer usage, and water management.

<p align="center">
  <a href="https://smartcropadvisorysystem.vercel.app/">
    <strong>🌐 Visit Live Website</strong>
  </a>
</p>

## 📌 About the Project

**CropIQ** is a Smart Crop Advisory System that uses machine learning and web technologies to provide agricultural recommendations based on soil and environmental conditions.

The platform aims to make agricultural information more accessible through a simple, user-friendly interface. Farmers can use its advisory features without creating an account or signing in.

## ✨ Features

- 🌾 **Crop Recommendation** – Recommends suitable crops based on soil nutrients and environmental conditions.
- 🍃 **Plant Disease Detection** – Analyzes uploaded leaf images to identify possible plant diseases.
- 🧪 **Fertilizer Recommendation** – Provides fertilizer-related guidance for agricultural needs.
- 💧 **Water Advisory** – Provides water-management recommendations.
- 🌦️ **Weather Information** – Displays weather-related information to support farming decisions.
- 📈 **Market Price Information** – Provides agricultural market price information.
- 🔓 **No Sign-in Required** – Access the available farmer advisory features without registration.
- 📱 **Responsive Interface** – Designed for convenient use across desktop and mobile devices.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, FastAPI |
| Machine Learning | Scikit-learn |
| Disease Detection | Python, Deep Learning |
| API Communication | REST API |
| Frontend Hosting | Vercel |
| Backend Hosting | Render |
| Version Control | Git and GitHub |

## 🏗️ System Architecture

```text
                 FARMER / USER
                       |
                       v
              CROPIQ WEB INTERFACE
               HTML, CSS, JavaScript
                       |
                       v
                  REST API
                       |
                       v
                FASTAPI BACKEND
                       |
          +------------+------------+
          |            |            |
          v            v            v
     Crop ML      Disease AI    Advisory
     Prediction   Detection     Services
          |            |            |
          +------------+------------+
                       |
                       v
                RESULTS TO USER
```

## 🚀 Live Deployment

| Component | Platform | Status |
|---|---|---|
| Frontend | Vercel | Deployed |
| Backend | Render | Deployed |

**Live Website:** https://smartcropadvisorysystem.vercel.app/

**Backend API:** https://smart-crop-advisory-system-2.onrender.com

## 📂 Project Structure

```text
Smart_Crop_Advisory_System/
│
├── backend/
│   ├── app.py
│   └── requirements.txt
│
├── plant-disease-detection/
│   └── Disease detection resources
│
├── index.html
├── style.css
├── script.js
├── manifest.json
├── sw.js
├── vercel.json
├── .vercelignore
├── .gitignore
├── .gitattributes
├── LICENSE
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Prajwal21-12/Smart_Crop_Advisory_System.git
```

### 2. Navigate to the Project

```bash
cd Smart_Crop_Advisory_System
```

### 3. Set Up the Backend

```bash
cd backend
```

Create and activate a virtual environment:

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 4. Run the Backend

```bash
uvicorn app:app --reload
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

FastAPI documentation:

```text
http://127.0.0.1:8000/docs
```

### 5. Run the Frontend

Open `index.html` in your browser or use the VS Code Live Server extension.

Make sure the frontend API configuration points to your running backend.

## 📡 API Integration

CropIQ uses a FastAPI backend to process requests from the frontend.

Example crop prediction request:

**Endpoint:**

```http
POST /predict
```

**Example request:**

```json
{
  "temperature": 30,
  "humidity": 70,
  "ph": 6.5,
  "rainfall": 120
}
```

The exact request fields depend on the backend endpoint schema.

## 🎯 Project Objectives

- Support data-driven agricultural decisions.
- Make crop recommendations more accessible.
- Help users identify possible plant diseases from leaf images.
- Provide useful fertilizer and water-management guidance.
- Make agricultural advisory tools accessible through a web platform.

## 🔮 Future Enhancements

- Integration of additional agricultural datasets.
- Improved disease detection and model accuracy.
- Multilingual support for regional farmers.
- Location-based agricultural recommendations.
- Enhanced weather and market data integration.
- Mobile application development.

## ⚠️ Disclaimer

CropIQ provides AI-generated agricultural recommendations for informational purposes. Disease predictions and farming recommendations should be verified with qualified agricultural experts before making important farming decisions.

## 👨‍💻 Developer

**Prajwal Harihara**

BE – Computer Science and Engineering (AI & ML)

GitHub: [@Prajwal21-12](https://github.com/Prajwal21-12)

## 📄 License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  🌱 <strong>CropIQ – Smarter Insights for Better Farming.</strong>
</p>
