# 🚀 TonnyFX - Derivatives Trading Platform

**TonnyFX** is a comprehensive derivatives trading platform with advanced bot builder, technical analysis tools, copy trading, and automated trading strategies.

## ✨ Key Features

### 🤖 **Bot Builder**
- Drag-and-drop strategy builder
- Visual backtesting engine
- Risk management parameters
- Pre-built trading strategies (MA Crossover, RSI Bounce, Bollinger Bands)

### 📊 **Technical Analysis Tools**
- Real-time charting (TradingView integration ready)
- Multiple technical indicators:
  - Moving Averages (SMA, EMA, WMA)
  - RSI (Relative Strength Index)
  - MACD (Moving Average Convergence Divergence)
  - Bollinger Bands
  - Volume Analysis
- Pattern recognition engine
- Trend analysis

### 🎯 **Digit Circles (Risk Management)**
- Portfolio risk visualization
- Asset-by-asset exposure breakdown
- Heat map display
- Drawdown monitoring
- Risk alerts

### 📋 **Copy Trading**
- Follow top performing traders
- Mirror trades in real-time
- Customizable risk limits
- Performance tracking & leaderboards
- Trader reputation system

### 💰 **Free Trading Bots**
- Pre-configured automated strategies
- Live and paper trading modes
- Performance statistics dashboard
- One-click deployment
- Strategy customization

### 🔄 **Advanced Features**
- Real-time WebSocket connections
- Multi-exchange support (Binance, Kraken, etc.)
- Portfolio management
- Trade history & reporting
- API access for automated trading

## 🛠️ Tech Stack

### Frontend
- **React 18** with TypeScript
- **Redux** for state management
- **Material-UI** for components
- **Recharts** for charting
- **Socket.io** for real-time updates
- **Axios** for API calls

### Backend
- **Node.js** with Express
- **TypeScript**
- **PostgreSQL** for data persistence
- **Redis** for caching & real-time features
- **Socket.io** for WebSockets
- **JWT** for authentication
- **Docker** for containerization

### DevOps
- **Docker & Docker Compose** for easy deployment
- **GitHub Actions** for CI/CD
- **PostgreSQL** database
- **Redis** cache layer
- **pgAdmin** for database management

## 📦 Project Structure

```
tonnyfx/
├── backend/                    # Express API server
│   ├── src/
│   │   ├── controllers/       # Route handlers
│   │   ├── services/          # Business logic
│   │   ├── models/            # Database models
│   │   ├── middleware/        # Custom middleware
│   │   ├── utils/             # Utility functions
│   │   ├── config/            # Configuration files
│   │   └── index.ts           # Server entry point
│   ├── Dockerfile
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/                   # React dashboard
│   ├── src/
│   │   ├── components/        # React components
│   │   ├── pages/             # Page components
│   │   ├── store/             # Redux store
│   │   ├── services/          # API services
│   │   ├── utils/             # Helper functions
│   │   ├── App.tsx
│   │   └── index.tsx
│   ├── public/
│   ├── Dockerfile
│   ├── package.json
│   └── tsconfig.json
│
├── docs/                       # Documentation
│   ├── API.md                 # API documentation
│   ├── ARCHITECTURE.md        # System architecture
│   ├── SETUP.md               # Setup guide
│   └── FEATURES.md            # Feature details
│
├── docker-compose.yml         # Docker composition
├── .env.example               # Environment variables template
├── .gitignore
└── LICENSE
```

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Node.js 18+ (for local development)
- PostgreSQL 15+ (if running without Docker)

### Using Docker (Recommended)

```bash
# Clone the repository
git clone https://github.com/Fgbbdr/tonnyfx.git
cd tonnyfx

# Create environment file
cp .env.example .env

# Start all services
docker-compose up -d

# Wait for services to be healthy (2-3 minutes)
docker-compose logs -f backend
```

Access TonnyFX:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001/api
- **Database Admin**: http://localhost:5050 (admin@tonnyfx.com / admin123)

### Local Development

```bash
# Backend setup
cd backend
npm install
npm run dev

# Frontend setup (new terminal)
cd frontend
npm install
npm start
```

## 📚 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh` - Refresh JWT token

### Trading
- `GET /api/trades` - Get trade history
- `POST /api/trades` - Create new trade
- `GET /api/trades/:id` - Get trade details

### Bots
- `GET /api/bots` - List all bots
- `POST /api/bots` - Create new bot
- `GET /api/bots/:id` - Get bot details
- `PUT /api/bots/:id` - Update bot
- `DELETE /api/bots/:id` - Delete bot
- `POST /api/bots/:id/backtest` - Backtest bot strategy

### Copy Trading
- `GET /api/traders` - Get top traders
- `GET /api/traders/:id` - Get trader details
- `POST /api/copy-trades` - Start copying trader
- `GET /api/copy-trades` - Get copy trade status

### Portfolio
- `GET /api/portfolio` - Get portfolio overview
- `GET /api/portfolio/risk` - Get risk analysis
- `GET /api/portfolio/performance` - Get performance metrics

### Market Data
- `GET /api/market/price/:symbol` - Get current price
- `GET /api/market/candles/:symbol` - Get candlestick data

## 🔐 Environment Variables

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/tonnyfx
DB_NAME=tonnyfx
DB_USER=tonnyfx
DB_PASSWORD=tonnyfx123

# Redis
REDIS_URL=redis://localhost:6379

# Authentication
JWT_SECRET=your-secret-key-change-in-production
JWT_EXPIRY=7d

# Server
NODE_ENV=development
BACKEND_PORT=3001
FRONTEND_PORT=3000

# External APIs
BINANCE_API_KEY=your-binance-key
BINANCE_API_SECRET=your-binance-secret

# Email (optional)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
```

## 📖 Documentation

- [API Documentation](./docs/API.md) - Detailed API reference
- [Architecture Guide](./docs/ARCHITECTURE.md) - System design
- [Setup Guide](./docs/SETUP.md) - Deployment instructions
- [Feature Guide](./docs/FEATURES.md) - Feature details

## 🧪 Testing

```bash
# Backend tests
cd backend
npm test
npm run test:coverage

# Frontend tests
cd frontend
npm test
npm run test:coverage
```

## 📊 Performance Monitoring

```bash
# View service logs
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f db

# View metrics
curl http://localhost:3001/metrics
```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## 📝 License

This project is licensed under the MIT License - see LICENSE file for details.

## 🆘 Support & Documentation

- **Issues**: [GitHub Issues](https://github.com/Fgbbdr/tonnyfx/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Fgbbdr/tonnyfx/discussions)
- **Documentation**: [Full Docs](./docs/)

## 🎯 Roadmap

- [ ] Advanced AI-powered bot strategies
- [ ] Mobile app (iOS/Android)
- [ ] Advanced order types (OCO, Trailing Stop)
- [ ] Signal marketplace
- [ ] Community features & social trading
- [ ] Advanced risk analytics
- [ ] Crypto & traditional forex integration
- [ ] Multi-language support

---

**Built with ❤️ by TonnyFX Team**

*Disclaimer: This platform is for educational and demonstration purposes. Always conduct thorough testing in paper trading mode before using real capital.*
