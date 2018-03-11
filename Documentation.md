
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

```python
from PyVerge import PyVerge

verge = PyVerge()

Hash = "e9e1551ab4ad3435adcb4be6d2f04286068a8bb15926ad4ba1f4b5eb4644d60d"

block_Info = verge.get_Block(Hash)

print(block_Info)

{
  "hash": "4181cb8e4274838c651efa85a46247a69c7ed91974e0d9808379656a262a033c",
  "confirmations": 264,
  "size": 1836,
  "height": 1945290,
  "version": 8196,
  "algo_id": 3,
  "algo": "blake",
  "mined_hash": "00000000000002395104afd0f58d74d454bf996a4892ae66fb32574d3518912c",
  "merkleroot": "aeda87b1e4ca186af37b363545072d46b2cd6cf2f590d6a31f7279d55b1fa238",
  "mint": 1560.4,
  "time": 1520782042,
  "nonce": 10680797,
  "bits": "1a02640a",
  "difficulty": 7017365.43163861,
  "previousblockhash": "073c00561b720f6a46d9eb8701297ee7c366a3286045bf8711eca7d55f11d7f4",
  "nextblockhash": "5566330a2eb9e51fd26a3558bc254629c6d813edd6d4d344ef3f0e600b55216f",
  "flags": "proof-of-work",
  "proofhash": "4181cb8e4274838c651efa85a46247a69c7ed91974e0d9808379656a262a033c",
  "entropybit": 0,
  "modifier": "e94c940a51a237d4",
  "modifierchecksum": "5e5dab2c",
  "tx": [
    "58f1beff9dee6d4b59b365ae7e370ba55127a817b7542281895b4d7ccdf00a1e",
    "bb24b287c991ac788af623a7ba350729e4c0e0a7145c58abea8f7d2c5e6f6889",
    "a1aac77256e68fe315824323ea640aa3758f2ccbb0302855e926722c97e5ce83",
    "925700f96fff0f8db2d64484eab001cec4ce0eb0cfd423c039d26dd38665c132",
    "42dcd327773e1ffbef7ad0ed66009ca753104e3555cdc236c0967bf744508d62"
  ],
  "signature": "3044022034dc7ff97611880772bd16dfb2b8745e6dffb47f4e274ebe14d531105245f3b102200b267c8f034672b2ae84ce5e38ae2a7d26930c5572f4575c266faa55808e3afb"
}
```

- get_Connectioncount()

get connection count returns the connection the function takes no parameters and returns the connection count to the user



```python

from PyVerge import PyVerge

verge = PyVerge()

connection = verge.get_Connectioncount()

print(connection)
#16



