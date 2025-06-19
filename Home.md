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

# Available types

`book_ticks` - top-of-the-book updates (usually provided by exchanges in realtime)
`deltas` - updates of individual orderbook levels (usually provided by exchanges with 100ms sampling)
`snapshots` - full orderbook snapshots which are taken infrequently 

To reconstruct an orderbook at a particular moment, you should start by taking the most recent snapshot and then apply subsequent orderbook changes from `deltas`.




