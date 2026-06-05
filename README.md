# 🐄 TrackUrVaccine: Smart Livestock Vaccination Monitoring & Fraud Detection

TrackUrVaccine is an automated, 100% client-side web application designed for rural veterinary healthcare. It processes Excel-based livestock data directly in the browser to track vaccination schedules and algorithmically detect fraudulent entries.

## 🚀 Features

### 1. Client-Side Processing Engine
- **No Backend Required:** Completely built with HTML, CSS, and Vanilla JavaScript.
- **Data Privacy:** Uses [SheetJS](https://sheetjs.com/) via CDN to process `.xlsx` files entirely within the browser—data never leaves the user's machine.
- **Single File Application:** All logic, styling, and UI routing are contained within a single `index.html` file.

### 2. Intelligent Fraud Detection Algorithm
The system scans uploaded datasets and flags anomalies based on a 4-layer rule engine:
- **GPS Mismatch (+40 points):** Flags if the `Assigned_Village` does not match the `GPS_Village`.
- **Impossible Speed (+20 points):** Flags if `Vaccination_Count` / `Time_Taken_Minute` > 10 (unrealistic injection speeds).
- **Duplicate Proof Image (+30 points):** Flags if the same `Proof_Image_Name` is used for multiple different entries.
- **Expired Vaccine (+50 points):** Flags if `Last_Vaccination_Date` is past the `Vaccine_Expiry_Date`.

Records are color-coded as **HIGH RISK**, **WARNING**, or **SAFE**.

### 3. Automated Vaccination Scheduling
- Dynamically calculates the `Next_Due_Date` (`Last_Vaccination_Date` + `Vaccination_Interval_Days`).
- Compares the calculated date to the current real-world date to categorize status:
  - 🔴 **OVERDUE**
  - 🟡 **DUE THIS WEEK**
  - 🟢 **UPCOMING**

### 4. Modern UI / UX
- **Google Material Theme:** Clean, crisp styling with dynamic hover effects, responsive data cards, and sticky navigation.
- **Processing Animation:** Features a 12-second progress overlay that cycles through system facts while the "engine" runs.
- **Export Capabilities:** One-click downloads for generating `.xlsx` reports of flagged anomalies and upcoming vaccination schedules.

## 🛠️ How to Run
Because there is no server-side code or node modules required, running the app is incredibly simple:

1. Clone or download this repository.
2. Double-click `index.html` to open it in any modern web browser.
3. Use the Demo Credentials to access the dashboard:
   - **Email:** `admin@trackvax.in`
   - **Password:** `admin123`
4. Navigate to the **Manage Data** tab and drop in an Excel file structured with the expected schema to see the dashboard in action.

## 📋 Required Excel Data Schema
For the data parser to work correctly, the uploaded Excel file (`Livestock_Data.xlsx`) must contain the following exact column headers:
- `Animal_ID`
- `Animal_Type`
- `Farmer_Name`
- `Village`
- `Last_Vaccination_Date`
- `Vaccine_Name`
- `Vaccination_Interval_Days`
- `Contact_Email`
- `Assigned_Village`
- `GPS_Village`
- `Vaccination_Count`
- `Time_Taken_Minute`
- `Proof_Image_Name`
- `Vaccine_Expiry_Date`

## 👨‍💻 Credits
**System Architecture & Frontend Development:**
- **Developer:** astronishinngg 
- **Contact:** nishantyadawad007@gmail.com
