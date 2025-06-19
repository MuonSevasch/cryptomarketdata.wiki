The official data loader utility for the historical crypto market data provider [cryptomd.net](https://cryptomd.net/).

# How to install & use
The loader is provided in a form of a python package which can be simply installed from PyPi repository using pip:
`pip install cryptomd`

To use it, you should obtain an authentication token from [Manage Account](https://cryptomd.net/Identity/Account/Manage) page. Once the token is obtained, data can be loaded in the following fashion:

```python
import cryptomarketdata
l = cryptomarketdata.get_loader(TOKEN)
l.load_period(exchange='binance',market='spot',md_type='book_ticks',symbols='BTCUSDT',start_date="2025-06-01",end_date="2025-06-01")
```

The data will be saved to `data` folder in the current working directory in `.parquet` format.

# Currently available data types 

* `book_ticks` - top-of-the-book updates (usually provided by exchanges in realtime)
* `deltas` - updates of individual orderbook levels (usually provided by exchanges with 100ms sampling)
* `snapshots` - full orderbook snapshots which are taken infrequently 

To reconstruct an orderbook at a particular moment, you should start by taking the most recent snapshot and then apply subsequent orderbook changes from `deltas`.

# Available markets

| **exchange** | **market** |               |
|--------------|------------|---------------|
| binance      | spot       |               |
| binance      | usd        | *USDT futures |
| binance      | coin       | *USD futures  |

Currently, only binance spot and futures are available, but we are planning to add options and other exchanges in the nearest future.

# Data format

We provide data in Apache Parquet format, highly efficient tabular binary format with compression. To work with it, we recommend to use Pandas (for Python) or Apache Arrow (for C++) 

# Contacts

This is a new project in an active development stage and would be happy to both hear any feedback or help with any problems. To reach us, please submit an issue here or send an email to hi@cryptomd.net




