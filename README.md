# 🌐 Cross-Chain Rebase Token

A protocol that allows users to deposit into a vault and receive **rebase tokens** that automatically grow in balance over time.  
Balances increase **linearly with time** and update dynamically on actions like minting, burning, transferring, or bridging.  

---

## ✨ Features

- **Vault Deposits** → Users deposit assets and receive rebase tokens.  
- **Dynamic Rebase Token** → `balanceOf` grows automatically without user interaction.  
- **Interest Rate Model**  
  - Global interest rate set by the protocol.  
  - Each user locks their rate at deposit time.  
  - Global rate can only **decrease** → rewards early adopters.  
- **Cross-Chain Ready** → Designed for bridging while preserving rebasing logic.  

---

## 🛠 Tech Stack

- **Solidity** → Smart contract development.  
- **Foundry** → Testing, deployment, and local blockchain (Forge, Cast, Anvil).  
- **ERC20 Extensions** → Custom rebase token logic.  
- **Optional Frontend** → React + Ethers.js (future integration).  

---

## 📖 Example Flow

1. Alice deposits **100 tokens** into the vault.  
2. She receives **100 rebase tokens** at 5% APY.  
3. Over time, her `balanceOf` grows automatically.  
4. Later deposits lock in lower APY as the global rate decreases.  

---

## 🚀 Developer Setup

### Build
```bash
forge build
