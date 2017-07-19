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

## cmdModule.js
> 基于netbeat-js-sdk-2.0.js封装的
### 引用说明
* es6的方式引入如下：
`import { wsInterface } from  ‘cmdModule.js’`
* global的方式如下：
  页面引入cmdModule.js, 并引入它依赖文件netbeat-js-sdk-2.0.js
### 接口说明

| 接口        | 描述    |
| --------   | -----:  |
| login        | ws登录deepwiser服务器      |
| sendCMD        | 给deepwiser服务器发送命令      |
| buildControlCMD        | 生成控制命令的数据      | 
| buildQueryStatusCMD        | 生成查询命令的数据      | 