# crossChain-Bridge API

[JSON RPC API Reference](#json-rpc-api-reference)

[RESTful API Reference](#restful-api-reference)

## JSON RPC API Reference

JSON PRC API 通用调用格式：

```shell
curl -X POST -H "Content-Type:application/json" --data '{"jsonrpc":"2.0","method":"方法名","params":参数,"id":1}' SERVER_URL
```

其中，`SERVER_URL`格式为`http://host:port/rpc`

成功返回的通用格式：

```shell
{"jsonrpc":"2.0","result":返回值,"id":1}
```

错误返回的通用格式：

```shell
{"jsonrpc":"2.0","error":{"code":错误码,"message":"错误信息","data":附加备注},"id":1}
```

*以下为了简洁对每个 API 说明只列出`参数`和`返回值`两项*

[swap.Swapin](#swap.Swapin)  
[swap.Swapout](#swap.Swapout)  
[swap.RecallSwapin](#swap.RecallSwapin)  
[swap.GetServerInfo](#swap.GetServerInfo)  
[swap.GetSwapStatistics](#swap.GetSwapStatistics)  
[swap.GetSwapin](#swap.GetSwapin)  
[swap.GetSwapout](#swap.GetSwapout)  
[swap.GetSwapinHistory](#swap.GetSwapinHistory)  
[swap.GetSwapoutHistory](#swap.GetSwapoutHistory)   

### swap.Swapin

申请换进置换

##### 参数：
```json
["充值交易哈希"]
```
##### 返回值：
```text
成功返回`Success`，失败返回错误。
```

### swap.Swapout

申请换出置换

##### 参数：
```json
["销毁交易哈希"]
```
##### 返回值：
```text
成功返回`Success`，失败返回错误。
```

### swap.RecallSwapin

申请撤消换进置换（只有在往共管账户中充值的交易中忘记填写交易备注或者备注格式错误时才能撤消）

##### 参数：
```json
["充值交易哈希"]
```
##### 返回值：
```text
成功返回`Success`，失败返回错误。
```

### swap.GetServerInfo

查询服务信息

##### 参数：
```text
[] (空)
```
##### 返回值：
```text
成功返回服务信息，失败返回错误。
```

### swap.GetSwapStatistics

查询统计信息

##### 参数：
```text
[] (空)
```
##### 返回值：
```text
成功返回统计信息，失败返回错误。
```

### swap.GetSwapin

查询换进置换

##### 参数：
```json
["充值交易哈希"]
```
##### 返回值：
```text
成功返回换进置换信息，失败返回错误。
```

### swap.GetSwapout

查询换出置换

##### 参数：
```json
["销毁交易哈希"]
```
##### 返回值：
```text
成功返回换出置换信息，失败返回错误。
```

### swap.GetSwapinHistory

查询换进置换历史，支持分页，从 offset (默认0) 开始选取前 limit (默认20) 项

##### 参数：
```shell
{"Address":"账户地址", "Offset":offset, "Limit":limit}
```
##### 返回值：
```text
成功返回换进置换历史，失败返回错误。
```

### swap.GetSwapoutHistory

查询换出置换历史，支持分页，从 offset (默认0) 开始选取前 limit (默认20) 项

##### 参数：
```shell
{"Address":"账户地址", "Offset":offset, "Limit":limit}
```
##### 返回值：
```text
成功返回换出置换历史，失败返回错误。
```

## RESTful API Reference

### GET /

查询服务信息

### GEt /serverinfo

查询服务信息

### GET /statistics

查询统计信息

### GET /swapin/{txid}

查询换进置换，txid 为充值交易哈希

### GET /swapout/{txid}

查询换出置换，txid 为销毁交易哈希

### GET /swapin/history/{address}?offset=0&limit=20

查询换进置换历史，支持分页，addess 为账户地址

### GET /swapout/history/{address}?offset=0&limit=20

查询换出置换历史，支持分页，addess 为账户地址

### POST /swapin/post/{txid}

申请换进置换，txid 为充值交易哈希

### POST /swapout/post/{txid}

申请换出置换，txid 为销毁交易哈希

### POST /swapin/recall/{txid}

申请撤消换进置换，txid 为充值交易哈希（只有在往共管账户中充值的交易中忘记填写交易备注或者备注格式错误时才能撤消）
