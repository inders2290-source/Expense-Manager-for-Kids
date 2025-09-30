# Expense Manager for Kids  

A colorful and interactive **expense tracker** built with **Angular 16, Tailwind CSS, and Chart.js**.  
This application is designed with a **child-friendly user interface** to help children learn the basics of money management by tracking income, expenses, and balance in a simple, engaging way.  

**Live Demo:** [https://expense-manager-for-kids.vercel.app/](https://expense-manager-for-kids.vercel.app/)  

---

## Features  

- **Dashboard Overview** – Displays total income, total expenses, and current balance.  
- **Transaction Management** – Add new income or expense records quickly.  
- **Filter Search** – Search transactions by date range, category, amount, or payment method.  
- **Reports** – Visualize income and expenses using Chart.js (doughnut and category charts).  
- **Budgets** – Create budgets for categories with visual progress bars and thresholds.  
- **Responsive Design** – Works across desktop, tablet, and mobile.  
- **Child-Friendly UI** – Bright visuals, bold colors, and simple navigation.  

---

## Tech Stack  

- **Framework:** Angular 16  
- **Styling:** Tailwind CSS  
- **Charts & Visualization:** Chart.js  
- **Icons:** Font Awesome  
- **Utilities:** RxJS, ngx-spinner  

---

## Project Structure  

```bash
Expense-Manager-for-Kids/
├── src/
│   ├── app/                     # Core Angular code
│   │   ├── classes/             # Custom classes
│   │   ├── components/          # Reusable UI components
│   │   ├── directives/          # Angular directives
│   │   ├── pipes/               # Custom pipes
│   │   ├── screens/             # Main screens (Overview, Reports, Budget)
│   │   └── services/            # Data and logic services
│   │
│   ├── assets/
│   │   └── images/              # Static images and icons
│   │
│   ├── index.html               # Main HTML file
│   ├── main.ts                  # App entry point
│   └── styles.css               # Global styles (Tailwind integrated)
│
├── angular.json                 # Angular project configuration
├── tailwind.config.js           # Tailwind setup
├── package.json                 # Dependencies and scripts
└── README.md
