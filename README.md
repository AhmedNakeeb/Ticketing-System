# 🌐 Cloud-Native IT HelpDesk & Ticketing System

A fully responsive, real-time internal IT Support and Ticketing System designed to streamline corporate technical support workflows. This project features a dual-interface architecture: an intuitive portal for employees to submit and track requests, and a robust administrative dashboard for IT teams to manage operations and analyze performance.

## 🚀 Key Features

### 👤 User Portal (`index.html`)
- **Real-Time Ticket Submission:** Employees can log technical issues instantly with urgency levels.
- **Live Ticket Tracking:** Dynamic visual timeline showing the exact phase of the ticket (`Pending`, `In Progress`, `Resolved`).
- **Interactive UI:** Smooth UX backed by animated status tracks and native Arabic localization (RTL support).

### 📊 Admin Dashboard (`admin.html`)
- **Centralized Management:** Complete control over ticket lifecycles (Assigning, Updating status, and Resolving).
- **Advanced Analytics:** Interactive visual data charts displaying ticket volume, resolution rates, and category distribution powered by **Chart.js**.
- **Data Exporting Engine:** - One-click generation of professional corporate PDF reports via **jsPDF** and **html2canvas**.
  - Direct data backup and export to Microsoft Excel formats using **SheetJS (XLSX)**.
- **Asynchronous Operations:** Secured connection to Firebase Realtime Database for instantaneous dashboard hot-reloads.

## 🛠 Tech Stack
- **Frontend:** HTML5, CSS3 (Custom variables & Flexbox/Grid), JavaScript (ES6+)
- **Backend/Database:** Firebase (Realtime Database & Authentication)
- **Libraries Used:** - [Chart.js](https://www.chartjs.org/) (Data Visualization)
  - [SweetAlert2](https://sweetalert2.github.io/) (Interactive Dialogs & Notifications)
  - [jsPDF](https://github.com/parallax/jsPDF) & [html2canvas](https://html2canvas.hertzen.com/) (PDF Report Generation)
  - [SheetJS](https://sheetjs.com/) (Excel Exporting)

## 🔧 Setup & Installation
1. Clone this repository to your local machine.
2. Open `index.html` or `admin.html`.
3. Replace the placeholder configurations in the script section with your own **Firebase Project Web App Credentials**.
