# About 
Welcome to the py-crypto wiki!
Here, you can find further documentation of the py-crypto library to better understand its usage and implementation. 

# Table of Contents
* [Installation](#installation)
* [Getting Started](#getting-started)
* [Connecting to an Exchange](#connecting-to-an-exchange)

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
This section will cover connecting to a cryptocurrency exchange. This is done by using the `Client` object. The `Client` object takes the following parameters:

|Parameter    |Data Type  |Notes
|-------------|-----------|----
|Exchange Name|String     |Exchange names are available as constants.|
|API Key      |String     |
|API Secret   |String     |

```python
client = pyc.Client([exchange-name], [your-api-key], [your-api-secret])
```

For example, you can connect to your Binance account as follows:

```python
BINANCE_API_KEY = "MY_BINANCE_API_KEY"
BINANCE_API_SECRET = "MY_BINANCE_API_SECRET"

binance = pyc.Client(pyc.Exchange.BINANCE, BINANCE_API_KEY, BINANCE_API_SECRET)
```
You are now connected to an exchange and are ready to interact with it. 

# Account Information


