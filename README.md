# DeFi Notes

Welcome to the **DeFi Notes** repository 📚

This repo contains basic materials, notes, and code examples related to Decentralized Finance (DeFi).

---

## 📖 Table of Contents

1. What is DeFi?
2. Core Protocols
3. Code Examples
4. Useful Links

---

## 🔑 What is DeFi?

**DeFi (Decentralized Finance)** is an ecosystem of financial applications built on blockchain. The main goal of DeFi is to provide users with full control over their assets without intermediaries.

---

## 🏦 Core Protocols

- **Uniswap** — decentralized exchange (DEX)
- **Aave** — lending and borrowing protocol
- **MakerDAO** — issuer of the DAI stablecoin
- **Compound** — lending protocol

---

## 💻 Code Examples

### Connecting to Ethereum with Web3.js
```javascript
const Web3 = require('web3');

// Connect to public RPC
const web3 = new Web3('https://mainnet.infura.io/v3/YOUR_INFURA_KEY');

(async () => {
  const latestBlock = await web3.eth.getBlockNumber();
  console.log('Latest block:', latestBlock);
})();
```

### Simple Smart Contract (Solidity)
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimpleStorage {
    uint256 private data;

    function set(uint256 _data) public {
        data = _data;
    }

    function get() public view returns (uint256) {
        return data;
    }
}
```

---

## 🔗 Useful Links

- [ethereum.org](https://ethereum.org)
- [uniswap.org](https://uniswap.org)
- [aave.com](https://aave.com)
- [compound.finance](https://compound.finance)

---

✍️ Author: ahnenerbe8888
