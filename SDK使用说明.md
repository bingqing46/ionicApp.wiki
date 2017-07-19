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
| 接口        | 描述    |
| --------   | :-----  |
| login        | ws登录deepwiser服务器      |
| sendCMD        | 给deepwiser服务器发送命令      |
| buildControlCMD        | 生成控制命令的数据      | 
| buildQueryStatusCMD        | 生成查询命令的数据      | 

## cmdModule.js
> 基于netbeat-js-sdk-2.0.js封装的，可复用的方法为NetbeatService，不可复用的是wsInterface，需要修改wsInterface接口所有方法的具体实现跟业务代码一致
### 引用说明
* es6的方式引入如下：
`import { wsInterface } from  ‘cmdModule.js’`
* global的方式如下：
  页面引入cmdModule.js, 并引入它依赖文件netbeat-js-sdk-2.0.js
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
| device        | 登录deepwiser成功后的回调      |
| key        | 接受来着deepwiser的数据上报回调，即上面的parseReceiveMessage 
| deepwiser离线的回调      |


#### buildQueryStatusCMD