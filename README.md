# CreditPulse 💳

**Master Your Credit Float** - An intelligent credit card management dashboard that helps you track billing cycles, maximize interest-free float periods, and optimize your spending.

![CreditPulse](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## 🚀 Live Demo

- **Landing Page**: [https://creditpulse.vercel.app](https://creditpulse.vercel.app)
- **Dashboard App**: [https://creditpulse.vercel.app/app](https://creditpulse.vercel.app/app)

## ✨ Features

### Dashboard
- 📊 **Float Tracking** - Real-time visibility into interest-free periods
- 💳 **Card Vault** - Manage all your credit cards in one place
- 🎯 **Spend Optimizer** - Know the best time to make purchases
- 📈 **Interest Calculator** - See the true cost of carrying balances
- 🏆 **FICO Insights** - Understand what impacts your credit score
- 📐 **Rule of 72** - Educational tool for compound interest
- 🛡️ **Float Strategy** - Learn to maximize your grace period
- 📝 **Spending Planner** - Track expenses with CSV import & receipt scanner
- 📅 **Timeline** - Visual calendar of all your card events
- 🌙 **Dark Mode** - Easy on the eyes

### Spending Planner
- ⚡ **Quick Add** - Preset buttons for common expenses
- 📄 **CSV Import** - Import bank statements
- 📸 **Receipt Scanner** - AI-powered receipt capture
- 📊 **Budget Tracking** - Category-based budgets
- 💰 **Float Impact** - See savings on each transaction

## 🛠️ Tech Stack

- **Frontend**: React 18 (via CDN)
- **Charts**: Chart.js 4.4
- **Styling**: CSS-in-JS with CSS Variables
- **Fonts**: Inter, DM Sans, JetBrains Mono
- **Deployment**: Vercel

## 📁 Project Structure

```
creditpulse/
├── public/
│   ├── index.html      # Landing page
│   └── app.html        # Dashboard application
├── package.json
├── vercel.json         # Vercel configuration
└── README.md
```

## 🚀 Deployment

### Deploy to Vercel

1. **Fork this repository**

2. **Connect to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Click "Deploy"

3. **That's it!** Your site will be live at `https://your-project.vercel.app`

### Local Development

```bash
# Clone the repository
git clone https://github.com/yourusername/creditpulse.git
cd creditpulse

# Install serve (optional)
npm install

# Start local server
npm start
# or simply open public/index.html in your browser
```

## 📱 Pages

| Route | Description |
|-------|-------------|
| `/` | Landing page with 3D card hero |
| `/app` | Full dashboard application |

## 🎨 Design System

### Colors
- **Primary**: `#F48120` (Orange)
- **Accent**: `#00c8a0` (Teal)
- **Success**: `#10b981`
- **Warning**: `#f59e0b`
- **Danger**: `#ef4444`

### Typography
- **Headings**: DM Sans (800 weight)
- **Body**: DM Sans (400-600 weight)
- **Numbers**: JetBrains Mono

## 📄 License

MIT License - feel free to use this project for personal or commercial purposes.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

Made with ❤️ by CreditPulse Team
