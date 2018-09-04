# About 
Welcome to the py-crypto wiki!
Here, you can find further documentation of the py-crypto library to better understand its usage and implementation. 

# Table of Contents
* [Installation](#installation)
* [Getting Started](#getting-started)
* [Connecting to an Exchange](#connecting-to-an-exchange)
* [Account Information](#account-information)
   * [get_all_balances()](#get_all_balances)
   * [get_balance()](#get_balance)
* [Market Information](#market-information)
   * [get_ticker()](#get_ticker)
   * [get_current_price()](#get_current_price)
* [Trade Execution](#trade-execution)
   * [create_market_order()](#create_market_order)
   * [create_limit_order()](#create_limit_order)
   * [cancel_order()](#cancel_order)
* [Order Information](#order-information)
   * [get_order_history()](#get_order_history)
   * [get_open_orders()](#get_open_orders)
   * [get_order_status()](#get_order_status)

# Installation
This part of the documentation covers the installation of **py-crypto**, which can be done using [pip](https://pip.pypa.io/en/stable/installing/#upgrading-pip), as follows:

```python
pip install py-crypto
```
# Getting Started
To get started with using the py-crypto library, we will begin by importing the py-crypto module:

```python
import pycrypto.client as pyc
```

# Connecting to an Exchange 
This section will cover connecting to a cryptocurrency exchange. This is done by using the `Client` object. 

## Parameters
|Parameter    |Data Type  |Required/Optional|Notes                               |
|-------------|-----------|-----------------|------------------------------------|
|Exchange Name|String     |Required         |Exchange names listed as Constants  |
|API Key      |String     |Required         |                                    |
|API Secret   |String     |Required         |                                    |

### Usage

```python
client = pyc.Client([exchange-name], [your-api-key], [your-api-secret])
```

For example, you can connect to your Binance account as follows:

```python
BINANCE_API_KEY = "MY_BINANCE_API_KEY"
BINANCE_API_SECRET = "MY_BINANCE_API_SECRET"

binance_client = pyc.Client(pyc.Exchange.BINANCE, BINANCE_API_KEY, BINANCE_API_SECRET)
```
You are now connected to an exchange and are ready to interact with it. 

# Account Information
The **py-crypto** offers several methods to retrieve metadata about your account, all of which can be accessed through your `Client` object. 

## get_all_balances()
The **get_all_balances()** method retrieves your account balance, in terms of quantity and equivalent dollar value, of each currency offered by the exchange. The method takes **no parameters** and can be used as follows:

### Usage
```python
client.get_all_balances()
```
## get_balance()
The **get_balance()** method retrieves the asset balance, in terms of quantity and and equivalent dollar value, of the currency specified by the user as an input parameter.

### Parameters

|Parameter    |Data Type  |Required/Optional|Notes                               |
|-------------|-----------|-----------------|------------------------------------|
|Currency     |String     |Required         |ie. "BTC", "ETH", "LTC", ...        |

## Usage

```python
client.get_balance([currency])
```

For example, you can retrieve your Bitcoin (BTC) balance as follows:

```python
client.get_balance("BTC")
```
# Market Information
## get_ticker()
The `get_ticker()` method retrieves current price metadata of a specific ticker specified as an input parameter. 

### Parameters
|Parameter    |Data Type  |Required/Optional|Notes                               |
|-------------|-----------|-----------------|------------------------------------|
|Ticker Symbol|String     |Required         |A string literal with the market name followed by the currency name, separated by a hyphen. (ie. "BTC-LTC", "BTC-ETH", "USDT-BTC", ...)     |

### Usage
```python
client.get_ticker([ticker-symbol])
```

For example, you can retrieve the current price metadata of Bitcoin (BTC) with respect to US Dollar Tether (USDT) as follows:

```python
client.get_ticker("USDT-BTC")
```
## get_current_price()
The `get_ticker()` method retrieves current price of a specific ticker, represented as a float data type. 
### Parameters
|Parameter    |Data Type  |Required/Optional|Notes                               |
|-------------|-----------|-----------------|------------------------------------|
|Ticker Symbol|String     |Required         |A string literal with the market name followed by the currency name, separated by a hyphen. (ie. "BTC-LTC", "BTC-ETH", "USDT-BTC", ...)     |

### Usage
```python
client.get_current_price([ticker-symbol])
```

For example, you can retrieve the current price metadata of Bitcoin (BTC) with respect to US Dollar Tether (USDT) as follows:

```python
client.get_current_price("USDT-BTC")
```
# Trade Execution
## create_market_order()
## create_limit_order()
## cancel_order()

# Order Information
## get_order_history()
## get_open_orders()
## get_order_status()
