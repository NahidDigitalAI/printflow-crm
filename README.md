# 🖨️ PrintFlow CRM — Office Daily Update & Order Manager

A sleek, lightweight, **single-file CRM web application** designed for printing, signage, and branding shops to replace manual Excel daily update sheets. Track daily orders, manage delivery workflows, collect customer dues, import legacy Excel sheets, and generate printable month-end financial reports—all running **100% locally in your browser** with zero backend setup.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)
![SheetJS](https://img.shields.io/badge/SheetJS-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)

---

## ✨ Key Features

- **📊 Dashboard & Live KPIs**
  - Track **Total Billed Amount**, **Total Paid** (with collection rate progress bar), **Total Due**, and **Delivery Status** counts at a glance.
  - Dynamic **Month Selector** (auto-populated from your order dates) plus an **All Months** view.
  - Real-time search by Memo No, Customer Name, Phone, Product, or Notes, with quick filter pills (`All`, `In Progress`, `Done`, `Delivered`, `Due Only`, `Cancelled`) and smooth pagination.

- **🚚 Delivery Tracker (Kanban Board)**
  - Visual 3-column board for **In Progress**, **Done / Ready for Pickup**, and **Delivered** orders.
  - Advance order status in one click.

- **💰 Due Ledger & Quick Collection**
  - Dedicated ledger listing all unpaid and partially paid orders sorted by highest due.
  - Click-to-call customer phone links and a 1-click **Collect Payment** modal supporting both partial and full payments.

- **📈 Printable Month-End Financial Report**
  - Interactive **Paid vs. Due** doughnut chart and **Daily Billed & Collected** bar chart powered by Chart.js.
  - Print-optimized layout for clean physical or PDF month-end statements.

- **📥 Smart Excel Importer (`.xlsx` / `.xls` / `.csv`)**
  - Drag & drop existing multi-sheet Excel workbooks directly in the browser using SheetJS.
  - Auto-detects sheets, cleans phone numbers and Excel serial dates, normalizes statuses, and previews rows before importing.
  - Supports **Replace Current Data** or **Merge & Skip Duplicates** modes.

- **🔒 100% Local & Private + Easy Backup**
  - All data is stored privately in your browser's `localStorage`—no server or database needed.
  - Built-in **Export CSV (Excel)**, **Export Due List**, **Backup JSON**, and **Restore JSON** tools.

---

## 🛠️ Tech Stack

- **Frontend:** Single-file HTML5 + Vanilla JavaScript
- **Styling:** Tailwind CSS (CDN) & Inter Font
- **Icons:** Lucide Icons
- **Charts:** Chart.js
- **Excel Parsing:** SheetJS (`xlsx`)
- **Storage:** Browser `localStorage`

---

## 🚀 Getting Started

### Option 1: Run Locally
1. Clone or download this repository:
   ```bash
   git clone https://github.com/your-username/printflow-crm.git
   ```
2. Open `office_crm.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).
3. Start adding orders or click **Import Excel** to load your existing `.xlsx` sheet!

### Option 2: Host Free on GitHub Pages
1. Rename `office_crm.html` to `index.html`.
2. Push to your GitHub repository.
3. Go to **Settings → Pages → Source**, select your `main` branch, and click **Save**.
4. Your CRM will be live at `https://your-username.github.io/printflow-crm/`.

---

## 📸 Screenshots

> _Tip: Add screenshots of your Dashboard, Delivery Tracker, and Month-End Report here!_
> ```markdown
> ![Dashboard Preview](./screenshots/dashboard.png)
> ```

---

## ⚠️ Important Note on Local Storage

Because PrintFlow CRM stores data locally in your browser's `localStorage`:
- Data stays private on your device and is not synced across different browsers or devices automatically.
- Use the **Backup JSON** button in the sidebar regularly to save a safe copy of your records.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
