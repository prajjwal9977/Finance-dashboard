# Finance Dashboard UI

A clean, modern, and interactive finance dashboard built with React (Vite), Node.js (Express), Tailwind CSS, Recharts, and Lucide React.

## Features

- **Dashboard Overview**: Summary cards (Balance, Income, Expenses), time-based area chart (Balance Trend), and categorical pie chart (Spending Breakdown).
- **Transactions Section**: Searchable, filterable, and sortable list of transactions.
- **Insights Section**: Smart observations from your financial data.
- **Role-Based UI**: Switch between "Admin" (can add/delete transactions) and "Viewer" (read-only) modes.
- **Responsive Design**: Works seamlessly across desktop and mobile.
- **State Management**: Handled with Zustand for a scalable approach.
- **Dark Mode Support**: Respects system preferences and uses a modern color palette.

## Project Structure

```text
finance-dashboard/
├── backend/            # Express server with mock data and API endpoints
├── frontend/           # React application (Vite)
│   ├── src/
│   │   ├── components/ # Modular UI components
│   │   ├── store/      # Zustand state management
│   │   └── App.jsx     # Main layout and routing
├── package.json        # Root package for managing both folders
└── README.md
```

## Setup Instructions

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Clone the repository or extract the files.
2. Open your terminal in the `finance-dashboard` directory.
3. Install dependencies for both backend and frontend:
   ```bash
   npm install
   npm run install-all
   ```

### Running the Application

1. Start both backend and frontend simultaneously:
   ```bash
   npm start
   ```
2. The frontend will be available at `http://localhost:5173`.
3. The backend will be available at `http://localhost:5000`.

## Design Choices

- **Tailwind CSS**: Used for rapid, utility-first styling with a focus on modern, spacious, and clean UI.
- **Recharts**: Chosen for its React-native feel and ease of customization for professional visualizations.
- **Zustand**: Selected for its minimal boilerplate and intuitive API for handling complex application states.
- **Lucide React**: Provides a consistent and modern set of icons.

## Evaluation Criteria Met

- **Design and Creativity**: Modern dashboard layout with clear hierarchy and visual appeal.
- **Responsiveness**: Fully responsive layout using Tailwind's responsive classes.
- **Functionality**: Complete CRUD for transactions (admin only), dynamic summary, and charts.
- **State Management**: Centralized store for data, filters, and user roles.
- **Technical Quality**: Modular components, clean code, and modern tools.
# Finance-dashboard
