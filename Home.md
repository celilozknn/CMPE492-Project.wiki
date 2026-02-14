# Stablecoin Flow Analysis – Wiki

<img src="https://github.com/user-attachments/assets/a08c0b3a-589d-4e6a-a428-55a3c9168847" 
     alt="stablecoins" 
     width="400" 
     style="display:block; margin-left:auto; margin-right:auto;" />


## Project Scope

This project analyzes stablecoin transaction flows across major blockchain networks.  
The focus is on extracting token transfer data, constructing graph representations, and analyzing flow patterns between addresses and networks.

Target networks include selected EVM-compatible chains such as:

- Ethereum  
- Polygon  
- Arbitrum  
- Avalanche  

Stablecoins to be analyzed will be finalized during early research (e.g., USDT, USDC, and other major assets).

---

## Core Components

The project is divided into three main phases:

### 1. Data Retrieval
- Identifying stablecoin contract addresses  
- Fetching token transfer events  
- Structuring and storing transaction data  

### 2. Analysis
- Graph construction (directed weighted graphs)  
- Address classification (user, contract, DEX, bridge, etc.)  
- Flow-based metrics (e.g., PageRank, max flow)  

### 3. Reporting & Visualization
- Basic web interface  
- Visual representation of transaction flows  
- Interpretation of findings  

---

## Research Focus

In addition to engineering implementation, the project explores:

- Cross-network bridge activity  
- Exchange-related flows  
- Volume concentration patterns  
- Possible correlations with market events  

---

## Meeting Notes

- You can find all meeting notes under `docs/meetings` under the project code files.

---

## Advisor

Prof. Can Özturan  
Boğaziçi University – Computer Science Department  

## Author

Celil Özkan  
Student ID: 2023400324  
