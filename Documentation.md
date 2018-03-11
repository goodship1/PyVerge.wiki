
- Importing PyVerge

```python
from PyVerge import PyVerge
```

- get_MoneySupply()

Gets the total money supply of coins takes no parameters 
```python 
from PyVerge import PyVerge

verge = PyVerge()

money  = verge.get_Moneysupply()
print(money)
#14696418118.83869
```
- get_Balance(address) 

Get Balance takes a string parameter for an address and returns the balance of the address

```python
from PyVerge import PyVerge

verge = PyVerge()

address = "DQkwDpRYUyNNnoEZDf5Cb3QVazh4FuPRs9"
balance = verge.get_Balance(address)
print(balance)
#2727317011.5310116
```
- get_Block(hash)

Get block takes a string which represents a hash a parameter and returns the block information to user

 


