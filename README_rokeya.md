# 🌐 Blockchain Validator Scraper  
### Built by **Rokeya**

A Python-based data scraper that automatically collects **blockchain validator information**, **network metadata**, and **market cap data** for Layer-1 blockchains between **$500M–$3B** market cap.

This project demonstrates skills in **API integration, web scraping, data engineering, and Excel/CSV automation**.

---

## 🚀 Features

- **Live Market Cap Filtering** using CoinGecko API  
- **Web Scraping** of validator/staking explorer pages  
- **Mainnet & Testnet Detection**  
- **Validator Keyword Analysis** (validator, baker, masternode, staking)  
- **Node Role Explanation** (Full Node vs Validator Node)  
- **Automated CSV + Excel Export**  
- Works in **Python** and **Jupyter Notebook**

---

## 📦 Installation

```
pip install -r requirements.txt
```

Or manually:

```
pip install requests pandas beautifulsoup4 openpyxl
```

---

## ▶️ Usage

### Run the Python File
```
python scraper.py
```

### Run in Jupyter Notebook
```
main()
```

---

## 📁 Output Files

Generated files:

```
blockchain_scrape.csv
blockchain_scrape.xlsx
```

Each includes:

- Blockchain name  
- Ticker  
- Market cap (live data)  
- Consensus mechanism  
- Mainnet + Testnet explorers  
- Validator page URL  
- Node role explanation  
- Scraped page title  
- Validator keyword match  

---

## 📂 Project Structure

```
blockchain-scraper/
│
├── scraper.py              
├── scraper.ipynb           
├── requirements.txt        
├── README.md               
└── output/
       ├── blockchain_scrape.csv
       └── blockchain_scrape.xlsx
```

---

## 🧠 Full Node vs Validator Node

### Full Node
- Stores blockchain data  
- Validates transactions  
- Provides RPC endpoints  

### Validator Node
- Participates in consensus  
- Proposes + validates blocks  
- Requires staking  
- Secures the network  

---

## 🛠 Tech Stack

- Python  
- Requests  
- BeautifulSoup4  
- Pandas  
- OpenPyXL  
- CoinGecko API  
- Jupyter Notebook  
- GitHub  

---

## ⭐ Why This Project Matters

This project highlights:

- Web scraping  
- Data engineering  
- Blockchain understanding  
- Automated pipelines  
- Clean, modular Python code  

Perfect for **portfolio & CV enhancement** for Rokeya.

---

## 📜 License

This project is licensed under the MIT License.

---

## ⭐ Support

If you find this project helpful, please ⭐ star the repository!
