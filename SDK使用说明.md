> 压缩包共两个文件：
> netbeat-js-sdk-2.0.js
> cmdMode.ts

## netbeat-js-sdk-2.0.js
> 封装ws的核心接口
### 引用说明
* es6的方式引入如下：
`import { netbeat } from ‘net beat-js-sdk-2.0.js’;`
* global的方式如下：
  去掉netbeat-js-sdk-2.0.js的第7行的export，直接拿全局方法netbeat可以使用
### 接口说明
可以不关注，在cmdModule做了二次封装

## cmdModule.js
> 基于netbeat-js-sdk-2.0.js封装的，可复用的方法为NetbeatService，不可复用的是wsInterface，需要修改wsInterface接口所有方法的具体实现跟业务代码一致
### 引用说明
* es6的方式引入如下：
`import { wsInterface } from  ‘cmdModule.js’`
* global的方式如下：
  页面引入cmdModule.js, 并引入它依赖文件netbeat-js-sdk-2.0.js，
  需要去掉头部的import依赖，neatbeat除外。
  接口wsInterface是一个纯业务的封装，你们可以把它单独拿出来，只复用cmdModule里面的NetbeatService对象。
  复用wsInterface，需要把wsInterface修改为一个普通的对象，现在是以类的方式编写,修改的思路如下：  

```
// es6
export wsInterface {
   login() {}
   sendCMD() {}
   buildControlCMD() {}
}
// es5
function wsInterface() {
}

wsInterface.prototype = {
  constructor: wsInterface,
  login: function(){},
  sendCMD: function(){},
  buildControlCMD: function(){}
}
```
### 使用说明
> 一般情况下控制的调用顺序是
```
let cmd = wsInterface.buildControlCMD(device, key, value);
wsInterface.sendCMD(cmd);
```
> 查询的调用顺序是
```
let cmd = buildQueryStatusCMD(groupStr, wiserIndexCodeStr, addrs);
wsInterface.sendCMD(cmd);
```
### 接口说明

| 接口        | 描述    |
| --------   | :-----  |
| login        | ws登录deepwiser服务器      |
| sendCMD        | 给deepwiser服务器发送命令      |
| buildControlCMD        | 生成控制命令的数据      | 
| buildQueryStatusCMD        | 生成查询命令的数据      | 
| parseReceiveMessage        | 处理deepwiser上报的方法      | 

#### login
| 参数        | 描述    |
| --------   | :-----  |
| id        | 用户id      |
| auth        | 用户auth，登录后返回的auth      |

> 在528行左右，这里有一个netbeatService.login,有三个参数需要业务重写，分别是
  `netbeatService.login(wsUrl, id ,auth, callback, receiveData, offline)`  

| 参数        | 描述    |
| --------   | :-----  |
| callback        | 登录deepwiser成功后的回调      |
| receiveData        | 接受来着deepwiser的数据上报回调，即上面的parseReceiveMessage      |
| offline        | deepwiser离线的回调      |

#### sendCMD
| 参数        | 描述    |
| --------   | :-----  |
| cmd        | 生成发送二进制数据的原始对象，就是通过buildControlCMD和buildQueryStatusCMD生成文件|

#### buildControlCMD
生成用于生成二进制文件的原始数据，不能复用，可以参考  

| 参数        | 描述    |
| --------   | :-----  |
| device        | 对象，符合下表数据格式     |
| key        | 无用数据，忽略 |
| value      | 发送的值    |

device符合的数据格式    

| 参数        | 描述    | 是否必须  |
| --------   | :-----  | :------- |
| homeId | 对象，符合下表数据格式     | Y |
| chatId        | groupIdStr，家的信息里 | Y |
| wiserId      | deepwiser的id    | N |
| wiserIndexCodeStr      | deepwiser的wiserIndexCodeStr    | Y |
| eCode      | 设备类型，见附件参考.png    | Y |
| type      | 地址类型，区分是反馈地址还是控制地址，1---show,2---control   | Y |
| addrType      | 地址类型,见附件参考.png的参考类型   | Y |
| addr      | 地址   | Y |
| valueType      | 0-1bit 1-1byte 2-2byte 4-4byte   | Y |
| value      | 值   | Y |
| knxInfo      |knx的一些信息   | N |
| name      | 设备名称   | N |


#### buildQueryStatusCMD
| 参数        | 描述    |
| --------   | :-----  |
| groupIdStr        | groupIdStr，家的信息里     |
| wiserIndexCodeStr        | deepwiser的wiserIndexCodeStr  |
| addrs      | 地址数组    |

addrs是一个对象数组，addrs的描述信息如下  

| 参数        | 描述    |
| --------   | :-----  |
| eCode        | 设备类型     |
| addr        | 地址  |

使用实例：  
wsInterface.buildQueryStatusCMD('xxxx','xx', [{eCode:3,addr:701},{eCode:3,addr:702}])

#### parseReceiveMessage
deepwiser的response返回解析以后的数据  

| 参数       | 描述    |
| --------   | :-----  |
| afn        | 参考附件Deepwiser通信协议规范,空调的afn统一为3，对应代码里是cmdModule的462行的分支     |
| wiserIndexCodeStr        | deepwiser的wiserIndexCodeStr  |
| data      | 解析后的数据信息，包含value，addr，deviceType，可以根据它们更新数据    |

####  附加说明
addrType说明  

| 值        | 描述    |
| --------   | :-----  |
| 0        | 开关     |
| 1        | 模式     |
| 2        | 风速     |
| 3        | 空调温度     |
| 4        | 室温     |

deviceType说明  

| 值        | 描述    |
| --------   | :-----  |
| 3        | 空调     |

value映射说明  

| 描述        | 映射关系    |
| --------   | :-----  |
| 开关        | 0-关，1-开     |
| 模式        | 0-自动，1-制冷，2-制热，3-干燥，4-通风|
| 风速        | 1-小，3-中，5-大|
