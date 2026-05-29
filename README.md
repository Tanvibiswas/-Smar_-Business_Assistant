# PS2 – Smart Business Assistant 🏪

A smart business management dashboard built for **Neurathon**, featuring real-time inventory tracking, order management, sales analytics, and ML-powered sales forecasting — all connected to Firebase Firestore.

---

## 🚀 Features

- **📦 Inventory Management** — Add, restock, and monitor stock levels with automatic low-stock warnings
- **🛒 Order Processing** — Place orders with live stock validation and automatic deduction
- **📋 Sales History** — View all past sales records pulled from Firebase
- **📊 Sales Analytics** — Interactive bar charts showing sales by item and daily vs weekly trends
- **💾 Export** — Download sales data as a CSV file
- **🔮 ML Sales Forecast** — 7-day sales prediction using Polynomial Regression

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Database | Firebase Firestore (NoSQL) |
| Charts | Chart.js |
| ML Model | Python, scikit-learn (Polynomial Regression) |
| ML Environment | Jupyter Notebook (Anaconda) |

---

## 📁 Project Structure

```
NEURATHON/
├── index_fixed.html              # Main dashboard (frontend + Firebase logic)
├── ps2neurathon.ipynb            # Jupyter Notebook with ML model
├── firebase_sales_data.csv       # Historical sales data exported from Firebase
└── 7_day_sales_forecast.csv      # ML model output (7-day forecast)
```

---

## ⚙️ Setup & Running Locally

### Prerequisites
- Python 3.x installed
- A Firebase project with Firestore enabled

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/ps2neurathon.git
   cd ps2neurathon
   ```

2. **Add your Firebase config**

   Open `index_fixed.html` and replace the `firebaseConfig` object with your own Firebase project credentials:
   ```js
   const firebaseConfig = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_PROJECT.firebaseapp.com",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_PROJECT.firebasestorage.app",
     messagingSenderId: "YOUR_SENDER_ID",
     appId: "YOUR_APP_ID"
   };
   ```

3. **Set Firestore Rules**

   In your Firebase Console → Firestore → Rules, set:
   ```js
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /{document=**} {
         allow read, write: if true;
       }
     }
   }
   ```

4. **Start local server**
   ```bash
   python -m http.server 8000
   ```

5. **Open in browser**
   ```
   http://localhost:8000/index_fixed.html
   ```

### Running the ML Forecast

1. Make sure `firebase_sales_data.csv` is in the same folder as the notebook
2. Open `ps2neurathon.ipynb` in Jupyter Notebook or Anaconda
3. Run all cells — this generates `7_day_sales_forecast.csv`
4. Place `7_day_sales_forecast.csv` in the same folder as `index_fixed.html`

---

## 🤖 ML Model — Polynomial Regression

### How it works

1. Sales data is exported from Firebase as `firebase_sales_data.csv`
2. Records are grouped and aggregated by date into daily totals
3. Each day is assigned a sequential `day_number` (0, 1, 2, ...)
4. A **degree-2 Polynomial Regression** model is trained on `day_number → quantity`
5. The model predicts sales for the next 7 days (days 21–27)
6. Predictions are saved to `7_day_sales_forecast.csv` and displayed in the dashboard

### Model Output (Sample)

| Day | Predicted Sales |
|-----|----------------|
| 21  | 78.69 units    |
| 22  | 77.27 units    |
| 23  | 75.41 units    |
| 24  | 73.12 units    |
| 25  | 70.38 units    |
| 26  | 67.21 units    |
| 27  | 63.60 units    |

---

## ⚠️ Model Limitations

1. **Small dataset** — The model was trained on only ~27 days of sales data. More data would significantly improve forecast accuracy.

2. **No seasonality or trends** — Polynomial Regression treats time as a simple numeric index. It cannot capture weekly patterns, holidays, promotions, or seasonal demand spikes.

3. **Overfitting risk** — A degree-2 polynomial may overfit to the specific shape of the training data, especially with a small dataset, leading to unreliable predictions beyond the training window.

4. **Monotonically decreasing forecast** — The model predicts a steady decline in sales (78 → 63 units). This reflects the trend in the training data but may not represent real future behavior.

5. **No item-level forecasting** — The model predicts total quantity sold across all items. It cannot forecast demand per individual product (e.g., bread vs. soap separately).

6. **No external factors** — The model only uses day number as a feature. It ignores external variables like price changes, weather, promotions, competitor activity, or supply disruptions.

7. **Static model** — The forecast is generated once from a fixed CSV export. It does not automatically retrain as new sales data is added to Firebase in real time.

8. **Short forecast horizon** — The model is only reliable for short-term predictions (7 days). Forecasting further into the future would likely produce increasingly inaccurate results.

### Suggested Improvements
- Use a larger dataset (3–6 months of data)
- Try time-series models like **ARIMA** or **Facebook Prophet**
- Add per-item forecasting
- Automate retraining when new Firebase data arrives

---

## 🔒 Security Note

The current Firestore rules allow **open read/write access** (`if true`). This is suitable for hackathon/demo purposes only. For any production deployment, implement Firebase Authentication and restrict rules accordingly.

---

## 👩‍💻 Built by

**Tanvi Biswas** — Neurathon Hackathon
