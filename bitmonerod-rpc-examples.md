## Initialize daemon connection

pymonero requires `bitmonerod` to be running. If it is not running on localhost at the default port, you can configure a different setting.

Using the default host and port,

```python
bitmonero = pymonero.Bitmonero()
print(bitmonero.to_JSON())
```

If you want to change the default host and port,

```python
daemon = pymonero.connections.Daemon('http://127.0.0.1","18083")
bitmonero = pymonero.Bitmonero(daemon)
print(bitmonero.to_JSON())
```

### Get current bitmonerod information

```python
get_info, err = bitmonero.get_info()
if err == 0:
    print(get_info.to_JSON())
else:
    print(get_info.error)
```
    
### Get daemon connections information

```python
get_connections, err = bitmonero.get_connections()
if err == 0:
    print(get_connections.to_JSON())
else:
    print(get_connections.error)
    
```

### Get block count

```python
block_count, err = bitmonero.get_block_count()
if err == 0:
    print('\nTotal block count: ' + str(block_count))
else:
    print(block_count.error)
```

### Get hard fork info

```python
hard_fork_info, err = bitmonero.hard_fork_info()
if err == 0:
    print(hard_fork_info.to_JSON())
else:
    print(hard_fork_info.error)
```

### Get block header information for most recent block from height

```python
last_block_header, err = bitmonero.get_last_block_header()
if err == 0:
    print(last_block_header.to_JSON())
else:
    print(last_block_header.error)
```

### Get block header information for a specific height

```python
height = 900000
block_header, err = bitmonero.get_block_header_by_height(height)
if err == 0:
    print(block_header.to_JSON())
else:
    print(block_header.error)
```

### Get block hash from height:

```python
height = 900000
block_hash, err = bitmonero.get_block_hash(height)
if err == 0:
    print(block_hash)
else:
    print(block_hash.error)
```

### Get all block information for most recent block from hash

```python
height = 900000
block_hash, err = bitmonero.get_block_hash(height)
block_info, err = bitmonero.get_block_by_hash(block_hash)
if err == 0:
    print(block_info.to_JSON())
else:
    print(block_info.error)
```

### Get information on any transactions in block

```python
txs, err = bitmonero.get_transactions(["d6e48158472848e6687173a91ae6eebfa3e1d778e65252ee99d7515d63090408","dc3947fda74980c24274767b583b4c22d24e9afd98ec2fea5a9e66dcd12ad543"])
if err == 0:
    for i in range(0,len(txs)):
        print(txs[i].to_JSON())
        print('\n\n')
else:
    print(txs.error)
    if hasattr(txs, 'missed_tx'):
        print(txs.missed_tx)
```

### Get block template information

```python
address = "44GBHzv6ZyQdJkjqZje6KLZ3xSyN1hBSFAnLP6EAqJtCRVzMzZmeXTC2AHKDS9aEDTRKmo6a6o9r9j86pYfhCWDkKjbtcns"
reserve_size = 200
block_template = bitmonero.get_block_template(address, reserve_size)
if err == 0:
    print(block_template.to_JSON())
else:
    print(block_template.error)
```