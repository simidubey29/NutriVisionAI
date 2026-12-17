# 🥗 NutriVision AI – AI-Powered Nutrition & Wellness Tracker

**NutriVision AI** is an AI-powered nutrition tracking and wellness analytics application designed to help users understand their eating habits, monitor daily nutritional intake, and develop healthier lifestyle habits.

Built using Python, Streamlit, Google's Gemini API, SQLite, and Plotly, the application combines AI-powered food analysis with interactive nutrition tracking and data visualization.

## ✨ Features

### 1. 🤖 AI-Powered Food Analysis
- Analyze food using AI-powered image analysis.
- Generate nutritional insights about food items.
- Understand the nutritional composition of meals.
- Make more informed food choices.

### 2. 🍽️ Food Diary & Meal Tracking
- Record daily food consumption.
- Maintain meal history.
- Track nutritional intake across meals.
- Keep food records organized.

### 3. 🔥 Calorie Tracking
- Monitor daily calorie consumption.
- Set personal calorie targets.
- Compare actual intake against daily goals.
- Understand daily calorie progress.

### 4. 💪 Macronutrient Tracking
- Monitor protein, carbohydrates, and fats.
- Understand daily macronutrient consumption.
- Track nutritional progress.

### 5. 💧 Hydration Tracker
- Record daily water consumption.
- Set personal hydration goals.
- Monitor water intake progress.

### 6. 📊 Nutrition Analytics Dashboard
- Visualize nutrition-related information.
- Monitor calorie and nutrient trends.
- Explore food consumption patterns.
- View progress through interactive charts.

### 7. 🎯 Personal Goals
- Configure personal nutrition targets.
- Set daily calorie and hydration goals.
- Monitor progress against selected targets.

### 8. 🗄️ Database Management
- Store meal and tracking records using SQLite.
- Maintain nutrition history.
- Retrieve previously recorded information.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web application |
| Google Gemini API | AI-powered food analysis |
| SQLite | Database management |
| Pandas | Data manipulation and processing |
| Plotly | Interactive data visualization |
| Pillow (PIL) | Image processing |

## 🏗️ Application Workflow

1. User uploads a food image or enters meal information.
2. Gemini API processes food-related information.
3. Nutrition information is presented to the user.
4. Users record meals and track daily intake.
5. SQLite stores relevant tracking information.
6. Streamlit dashboard displays nutrition analytics and progress.

## 📂 Project Structure

```text
NutriVision_AI/
│
├── app.py
├── database.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── assets/
│
└── other project modules/
```

*The structure above is illustrative. Actual files and folders depend on the project implementation.*

## ⚙️ Installation & Setup

### Step 1: Clone the repository

```bash
git clone https://github.com/simidubey29/NutriVisionAI.git
```

### Step 2: Navigate to the project directory

```bash
cd NutriVisionAI
```

### Step 3: Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 4: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure Gemini API

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Get your API key from [Google AI Studio](https://aistudio.google.com/apikey).

Never share or commit your actual API key.

### Step 6: Run the application

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal.

## 🎯 Project Objectives

- Make nutrition tracking easier and more accessible.
- Use artificial intelligence to provide food-related insights.
- Help users understand their eating habits.
- Encourage awareness of calorie and nutrient consumption.
- Combine AI, data processing, database management, and visualization in one application.

## 🚀 Future Improvements

- Advanced food recognition and portion estimation.
- More detailed nutritional reports.
- Weekly and monthly nutrition comparisons.
- Personalized meal recommendations.
- Exportable nutrition reports.
- Enhanced mobile-friendly interface.

## ⚠️ Disclaimer

Nutritional values generated through AI are estimates and may not always be accurate. They should not be considered medically verified information or a replacement for professional dietary advice.

## 👩‍💻 Developer

**Simi Dubey**

- GitHub: [@simidubey29](https://github.com/simidubey29)
- Project: [NutriVision AI](https://github.com/simidubey29/NutriVisionAI)

---

**NutriVision AI – Discover Your Food. Understand Your Nutrition. Build Healthier Habits.** 🥗
