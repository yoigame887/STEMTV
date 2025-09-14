# 🪙 OroSwap Automation BOT 

Automated trading bot for **OroSwap DEX** on Zig Network.  
Perform swaps, manage liquidity, and farm airdrop eligibility with minimal effort. 🚀

---

## 🌟 Features

- 💱 **Automated Swapping**: Executes 10 swaps per cycle, alternating ORO↔ZIG  
- 📈 **Liquidity Management**: Adds and removes liquidity automatically each cycle  
- 👥 **Multi-Wallet Support**: Supports multiple private keys or mnemonics  
- 📝 **Point Tracking**: Monitors earned points to maximize airdrop chances  
- ⏰ **Daily 24h Cycles**: Runs in continuous intervals  
- 🔄 **Spread & Slippage Protection**: 10% max spread and slippage tolerance  
- 🛡️ **Error Resilience**: Continues even if individual transactions fail  

---

## 📋 Prerequisites

- **Node.js** v16 or higher  
- **npm** 
- ZIG & ORO tokens in each wallet  
- **Private keys or 12‑word mnemonic phrases**

---

## 🚀 Getting Started

### 1. Clone the Repo

```bash
git clone https://github.com/cryptodai3/OroSwap-Automation-Bot.git
````
```bash
cd OroSwap-Automation-Bot
````

### 2. Install Dependencies

```bash
npm install
```

### 3. Setup Environment Variables

```bash
nano .env
```

#### `.env` Example:

```env
PRIVATE_KEY_1=0xabc123...your_first_key
PRIVATE_KEY_2=0xdef456...your_second_key
# Continue for additional wallets...
```

---

## ⚙️ Configuration Parameters

| Setting       | Description                                               | Default                 |
| ------------- | --------------------------------------------------------- | ----------------------- |
| `SWAP_CYCLES` | Total number of swaps per cycle (2nd prompt or codebased) | 10                      |
| `LIQ_AMOUNT`  | Amount of ORO/ZIG to add/remove in liquidity pool         | e.g., `1 ORO + 0.5 ZIG` |
| `MAX_SPREAD`  | Max slippage or spread allowed                            | 0.10 (10%)              |
| `GAS_MODE`    | Gas price strategy (`auto`, `fast`, custom)               | `auto`                  |

You can customize these directly in the `orobot.js` code.

---

## 🏃‍♂️ Running the Bot

```bash
node orobot.js
```

You'll be prompted:

```
Enter number of swap-launch cycles: 5
```

The bot will then:

1. Loop through each account in `.env`
2. Perform swap and liquidity ops
3. Track total points earned
4. Log transactions and statuses

---

## 📊 Transaction Workflow

Each cycle includes:

1. **10 Swaps** – alternating ORO → ZIG and back
2. **Add Liquidity** – deposit into pool
3. **Remove Liquidity** – withdraw LP tokens
4. **Record Punkte** – display latest points and swaps

---

## 🔧 Troubleshooting

* **"Insufficient funds"** – Ensure wallets have both ORO and ZIG + gas
* **"Invalid private key"** – Check your key/mnemonic format
* **RPC timeouts** – Verify `https://rpc.zigscan.net/` is reachable
* **Swap failed** – Pool may be overloaded; reduce frequency

---

## 🛡️ Safety & Best Practices

* Use **test or dedicated wallets** only
* Review 24‑hour logging before leaving it running
* Manually set `GAS_MODE = 'auto'` for safe pricing
* Start with small cycles to confirm behavior

---

## 🌾 Happy Farming!

Crafted with ❤️ by [CryptoDai3](https://t.me/cryptodai3) × [YetiDAO](https://t.me/YetiDAO)

---

## ☕ Buy Me a Coffee

* **EVM:** `0x49bb35693e9631760d2f3519e7db1dd618580a6a`
* **TON:** `UQDDYNRWZI12zMfXYBoy300ydECC5uouMUFLd_yZa6ZO4Jsm`
* **SOL:** `2PhLDFnyX8whHDMBbfGSFoLnVEsei6TYxyiqpDzPGyT1`
* **SUI:** `0xf3b008f8aac4b92195176aad27a892c565c216fd5c07bc99c70edb8394e23b59`

---

## 🔒 Security & Disclaimer

⚠️ Use responsibly:

* **For Testnet Use Only**
* **No mainnet wallets** — use burners
* **Keep keys safe** — don’t share
* **DYOR** — review code before use
* **No liability** — you’re on your own, devs aren't responsible

---

## 🙌 Support the Mission

Help us grow this tool:

⭐ Star this repo  
🔗 Share with fellow airdrop hunters  
🧠 Contribute ideas, PRs, or guides  
🧪 Suggest new module integrations  

---

## 📄 License

Licensed under the **MIT License** — free to use, improve, and fork.

---
