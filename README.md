# SalesGenie – AI-Powered Intelligent Sales Forecasting Platform

SalesGenie is an intelligent sales management and forecasting platform that combines customer relationship management, predictive analytics, and sales performance monitoring into a unified dashboard.

The platform helps businesses manage leads, analyze sales data, predict future revenue, and make data-driven strategic decisions.

## Project Overview

SalesGenie integrates frontend visualization, backend APIs, database management, and machine learning techniques to provide actionable sales insights.

### Key Features

- **User Login:** Access the SalesGenie workspace.
- **Interactive Dashboard:** Monitor leads, companies, and sales performance.
- **Lead Management:** Manage potential customers and business information.
- **Lead Intelligence:** Analyze customer and company information.
- **Lead Scoring:** Evaluate potential customers based on defined scoring factors.
- **Conversation Analysis:** Analyze customer interactions and identify follow-up opportunities.
- **AI Outreach:** Generate personalized sales communication drafts.
- **Sales Prediction:** Forecast future sales, revenue, and profit.
- **Sales Performance Analytics:** Analyze products, salespeople, and regional performance.
- **Strategic Information:** Support business decisions using sales insights.
- **HubSpot Integration:** Import CRM contacts, companies, and engagement information.

## Technology Stack

### Frontend
- React
- TypeScript
- Vite
- Tailwind CSS

### Backend
- Python
- FastAPI
- Uvicorn
- REST APIs

### Database
- PostgreSQL

### Machine Learning and Data Analytics
- Pandas
- NumPy
- Scikit-learn
- Ridge Regression
- Time-Series Forecasting

## Project Structure

```text
SalesGenie/
├── backend/
│   ├── app/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── api/
│   ├── datasets/
│   ├── main.py
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── App.tsx
│   ├── package.json
│   └── vite.config.ts
│
└── .gitignore
```

## Sales Forecasting

The forecasting module processes historical sales transaction data and generates predictions for future business performance.

### Input Data

- Transaction ID
- Sale date
- Product name
- Product category
- Salesperson
- Region
- Units sold
- Unit price
- Unit cost
- Revenue
- Cost
- Profit

### Prediction Outputs

- Predicted sales units
- Forecasted revenue
- Estimated profit
- Product-wise performance
- Sales trends
- Business recommendations

The project uses Ridge Regression for time-series sales forecasting.

## Installation and Execution

### Prerequisites

- Python
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Harika-09kola/SalesGenie.git
cd SalesGenie
```

### 2. Backend Setup

Open a terminal in the backend directory:

```powershell
cd backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
```

Configure the backend environment variables and PostgreSQL database before starting the application.

### 3. Run the Backend

```powershell
python -m uvicorn main:app --host 127.0.0.1 --port 8001
```

Backend API:

http://127.0.0.1:8001

Swagger API Documentation:

http://127.0.0.1:8001/docs

### 4. Frontend Setup

Open a separate terminal:

```powershell
cd frontend
npm.cmd install
npm.cmd run dev
```

Frontend application:

http://localhost:5173

Configure the frontend API URL to connect to the backend on port 8001.

## System Architecture

```text
          User
            │
            ▼
    React Frontend
    Interactive Dashboard
            │
            ▼
      FastAPI Backend
        REST APIs
            │
    ┌───────┼────────┐
    ▼       ▼        ▼
PostgreSQL  ML     Sales Data
Database  Models   Processing
            │
            ▼
   Predictions & Insights
```

## Project Objectives

- Simplify sales and lead management.
- Predict future sales and revenue.
- Monitor business performance through interactive dashboards.
- Analyze product and salesperson performance.
- Support data-driven strategic decisions.
- Improve sales planning and customer engagement.

## Security

Environment files, database credentials, and local dependencies are excluded from the repository using `.gitignore`.

## Project Team

This project was developed as a team-based academic project.

## Conclusion

SalesGenie brings together CRM functionality, predictive analytics, and sales intelligence to help organizations transform historical sales data into meaningful business insights and informed decisions.
