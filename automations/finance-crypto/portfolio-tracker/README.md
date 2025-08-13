# Crypto Portfolio Performance Tracker

## 🇹🇷 Türkçe Açıklama

Kripto para portföyünüzü takip eden ve performans analizi yapan otomasyon. Gerçek zamanlı fiyat güncellemeleri, kar/zarar hesaplamaları ve yatırım önerileri sunar.

### 🎯 Özellikler
- ✅ Gerçek zamanlı portföy değerlendirmesi
- ✅ Çoklu borsa entegrasyonu
- ✅ Kar/zarar analizi
- ✅ Risk yönetimi uyarıları
- ✅ DeFi yield takibi

---

## 🇬🇧 English Description

Automation that tracks your cryptocurrency portfolio and performs performance analysis. Provides real-time price updates, profit/loss calculations, and investment recommendations.

### 🎯 Features
- ✅ Real-time portfolio valuation
- ✅ Multi-exchange integration
- ✅ Profit/loss analysis
- ✅ Risk management alerts
- ✅ DeFi yield tracking

## ⚙️ Configuration

### Required APIs
```env
COINBASE_API_KEY=your_coinbase_key
BINANCE_API_KEY=your_binance_key
COINGECKO_API_KEY=your_coingecko_key
DEBANK_API_KEY=your_debank_key
```

### Portfolio Setup
```json
{
  "portfolio": {
    "BTC": {
      "amount": 0.5,
      "average_buy_price": 45000,
      "exchanges": ["coinbase", "binance"]
    },
    "ETH": {
      "amount": 2.0,
      "average_buy_price": 3200,
      "exchanges": ["binance"],
      "staking": {
        "amount": 1.0,
        "validator": "ethereum_2_staking",
        "apy": 5.2
      }
    }
  }
}
```

## 📊 Analytics Features

### Performance Metrics
- **Total portfolio value**: Real-time USD/EUR valuation
- **24h/7d/30d returns**: Performance tracking
- **Asset allocation**: Diversification analysis
- **Risk metrics**: VaR, Sharpe ratio calculations

### DeFi Integration
- **Yield farming tracking**: LP token performance
- **Staking rewards**: Validator performance monitoring
- **Lending protocols**: Interest rate tracking
- **Cross-chain analysis**: Multi-blockchain portfolio

---

## 🔗 Related Automations
- [Trading Signal Generator](../trading-signals/)
- [DeFi Yield Optimizer](../defi-yield-optimizer/)
- [Risk Assessment Calculator](../risk-calculator/)