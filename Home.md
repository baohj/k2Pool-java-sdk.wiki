## k2Pool-java-sdk 使用教程：https://github.com/baohj/k2Pool-java-sdk

## 获取token

**接口地址** `/user-server/k2Pool/getToken`

**请求方式** `POST`

**Content-Type** `["application/json"]`


**请求参数**

	| 参数名称         | 参数说明     |     请求类型 |  是否必须      |  数据类型   |
	| ------------ | -------------------------------- |-----------|--------|----|
	| aesKeyEncry  | 加密后的自定义秘钥 |   body    |   false   |string  |
	| bodyEncry  | 使用自定义秘钥加密后的请求参数 |   body    |   false   |string  |

**请求示例**

	{
		"aesKeyEncry": "",
		"bodyEncry": ""
	}

**响应参数**

| 参数名称   | 参数说明            |    类型 |
| ----------| -------------------|--------|
| code      |响应码，000000 表示成功;其他为请求失败 |    string   |
| data      |响应数据      |string|
| msg       |响应描述信息      |    string   |
| token     |     api token      |  string|

**响应示例**

	{
		"code": "",
		"data": {
			"token": ""
		},
		"msg": ""
	}

## 全网数据

**接口地址** `/miner-server/k2Pool/network`

**请求方式** `POST`

**Content-Type** `["application/json"]`

**请求参数**

| 参数名称         | 参数说明     |     请求类型 |  是否必须      |  数据类型   |
| ------------ | -------------------------------- |-----------|--------|----|
| token         |      token 令牌   |     header        |       true      | string   |
            


**响应参数**

|          | 参数名称         | 参数说明                             |    类型 |
| -------  | ------------ | -------------------|-------|
|   | code     |响应码，000000 表示成功;其他为请求失败      |    string   |
|   | data     |响应数据      |    string   |
|   | msg     |响应描述信息      |    string   |
| netWordData  |     |全网数据      |       |
| | activeMiner         |     全网活跃矿工      |  integer(int64)   |
|  | perDayBlocks         |     全网今日出块数      |  integer(int64)   |
|            | power         |     全网算力      |  number   |
|            | totalBlockAward         |     全网累计出块奖励      |  number   |
| sixtyFourGasVO  |     |64G扇区gas封装成本      |       |
| | cost         |     总成本      |  number   |
| | gas         |     gas费用      |  number   |
| | pledge         |     质押费      |  number   |
| thirtyTwoGasVO  |     |32G扇区gas封装成本      |       |
|  | cost         |     总成本      |  number   |
|  | gas         |     gas费用      |  number   |
|  | pledge         |     质押费      |  number   |


**响应示例**

	{
		"code": "",
		"data": {
			"netWordData": {
				"activeMiner": 0,
				"perDayBlocks": 0,
				"power": 0,
				"totalBlockAward": 0
			},
			"sixtyFourGasVO": {
				"cost": 0,
				"gas": 0,
				"pledge": 0
			},
			"thirtyTwoGasVO": {
				"cost": 0,
				"gas": 0,
				"pledge": 0
			}
		},
		"msg": ""
	}

## 平台数据

**接口地址** `/miner-server/k2Pool/platform`

**请求方式** `POST`

**Content-Type** `["application/json"]`

**请求参数**

| 参数名称         | 参数说明     |     请求类型 |  是否必须      |  数据类型   |
| ------------ | -------------------------------- |-----------|--------|----|
| token         |      token 令牌   |     header        |       true      | string   |


**响应参数**

| 参数名称         | 参数说明                             |    类型 |
| ------------ | -------------------|-------|
| code     |响应码，000000 表示成功;其他为请求失败      |    string   |
| data     |响应数据      |    平台数据   |
| msg     |响应描述信息      |    string   |
| activeMiner         |     平台活跃矿工      |  integer(int64)   |
| perDayBlocks         |     平台今日出块数      |  integer(int64)   |
| power         |     平台算力      |  number   |
| totalBlockAward         |     平台累计出块奖励      |  number   |


**响应示例**

	{
		"code": "",
		"data": {
			"activeMiner": 0,
			"perDayBlocks": 0,
			"power": 0,
			"totalBlockAward": 0
		},
		"msg": ""
	}


## 矿工数据

**接口地址** `/miner-server/k2Pool/miner`

**请求方式** `POST`

**Content-Type** `["application/json"]`

**请求参数**

| 参数名称         | 参数说明     |     请求类型 |  是否必须      |  数据类型   |
| ------------ | -------------------------------- |-----------|--------|----|
| minerId  | 矿工id |   body    |   false   |string  |
| token         |      token 令牌   |     header        |       false      | string   |

**请求示例**

	{
		"minerId": ""
	}

**响应参数**

| 参数名称         | 参数说明                             |    类型 |
| ------------ | -------------------|-------|
| code     |响应码，000000 表示成功;其他为请求失败      |    string   |
| data     |响应数据      |    string   |
| msg      |响应描述信息   |    string   |
| balanceMinerAccount         |     总资产、挖矿账户余额, 单位FIL      |  number   |
| balanceMinerAvailable         |     矿工可用余额,单位FIL      |  number   |
| balanceWorkerAccount         |     Worker账户余额      |  number   |
| blocksPerDay         |     当天出块份数      |  integer(int64)   |
| lockAward         |     挖矿琐仓、锁仓收益, 单位FIL      |  number   |
| postBalance         |     PoSt账户余额      |  number   |
| powerAvailable         |     有效算力, 单位B      |  number   |
| powerIncreasePerDay         |     算力增速, 单位B      |  number   |
| sectorAvailable         |     扇区总数、有效状态扇区数量      |  integer(int32)   |
| sectorError         |     错误状态扇区数量      |  integer(int32)   |
| sectorPledge         |     扇区质押, 单位FIL      |  number   |
| sectorProving         |     有效扇区、证明状态扇区数量      |  integer(int32)   |
| sectorSize         |     扇区大小,单位GB      |  integer(int64)   |
| sectorTotal         |     扇区总数      |  integer(int32)   |
| totalBlockAward         |     累计出块奖励,单位FIL      |  number   |
| totalBlocks         |     累计出块份数      |  integer(int64)   |

**响应示例**

	{
		"code": "",
		"data": {
			"balanceMinerAccount": 0,
			"balanceMinerAvailable": 0,
			"balanceWorkerAccount": 0,
			"blocksPerDay": 0,
			"lockAward": 0,
			"postBalance": 0,
			"powerAvailable": 0,
			"powerIncreasePerDay": 0,
			"sectorAvailable": 0,
			"sectorError": 0,
			"sectorPledge": 0,
			"sectorProving": 0,
			"sectorSize": 0,
			"sectorTotal": 0,
			"totalBlockAward": 0,
			"totalBlocks": 0
		},
		"msg": ""
	}

## 用户数据

**接口地址** `/miner-server/k2Pool/user`

**请求方式** `POST`

**Content-Type** `["application/json"]`

**请求参数**

| 参数名称         | 参数说明     |     请求类型 |  是否必须      |  数据类型   |
| ------------ | -------------------------------- |-----------|--------|----|
| apiKey  | 用户apiKey |   body    |   false   |string  |
| token      |      token 令牌   |     header  |false | string |

**请求示例**

	{
		"apiKey": ""
	}

**响应参数**

| 参数名称         | 参数说明                             |    类型 |
| ------------ | -------------------|-------|
| code     |响应码，000000 表示成功;其他为请求失败      |    string   |
| data     |响应数据      |    array   |
| msg     |响应描述信息      |    string   |
| balanceMinerAccount         |     总资产、挖矿账户余额, 单位FIL      |  number   |
| balanceMinerAvailable         |     矿工可用余额,单位FIL      |  number   |
| balanceWorkerAccount         |     Worker账户余额      |  number   |
| blocksPerDay         |     当天出块份数      |  integer(int64)   |
| lockAward         |     挖矿琐仓、锁仓收益, 单位FIL      |  number   |
| postBalance         |     PoSt账户余额      |  number   |
| powerAvailable         |     有效算力, 单位B      |  number   |
| powerIncreasePerDay         |     算力增速, 单位B      |  number   |
| sectorAvailable         |     扇区总数、有效状态扇区数量      |  integer(int32)   |
| sectorError         |     错误状态扇区数量      |  integer(int32)   |
| sectorPledge         |     扇区质押, 单位FIL      |  number   |
| sectorProving         |     有效扇区、证明状态扇区数量      |  integer(int32)   |
| sectorSize         |     扇区大小,单位GB      |  integer(int64)   |
| sectorTotal         |     扇区总数      |  integer(int32)   |
| totalBlockAward         |     累计出块奖励,单位FIL      |  number   |
| totalBlocks         |     累计出块份数      |  integer(int64)   |
                        

**响应示例**

	{
		"code": "",
		"data": [
			{
				"balanceMinerAccount": 0,
				"balanceMinerAvailable": 0,
				"balanceWorkerAccount": 0,
				"blocksPerDay": 0,
				"lockAward": 0,
				"postBalance": 0,
				"powerAvailable": 0,
				"powerIncreasePerDay": 0,
				"sectorAvailable": 0,
				"sectorError": 0,
				"sectorPledge": 0,
				"sectorProving": 0,
				"sectorSize": 0,
				"sectorTotal": 0,
				"totalBlockAward": 0,
				"totalBlocks": 0
			}
		],
		"msg": ""
	}