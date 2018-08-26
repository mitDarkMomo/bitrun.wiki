在`Nervos AppChain`环境下开发`Dapp`流程分为三步：
1. 开发前端应用；
2. 编写智能合约，智能合约包含了链上处理业务的所有逻辑；
3. 打通前端应用与链上智能合约的数据交互。

---
## 步骤一、前端开发
1. **用脚手架搭建工程**
```
yarn global add create-react-app                    // install create-react-app

create-react-app first_forever && cd first_forever  // 创建 first_forever 工程
```
创建的工程目录如下：
```
├── README.md
├── package.json
├── public
│   ├── favicon.ico
│   ├── index.html
│   └── manifest.json
└── src
    ├── App.css
    ├── App.js
    ├── App.test.js
    ├── index.css
    ├── index.js
    ├── logo.svg
    ├── public
    └── registerServiceWorker.js
```

2. **引入Nervos.js**

[`Nervos.js`介绍和使用文档](https://www.npmjs.com/package/@nervos/chain)

引入方式：
- 在`package.json`文件中指明`nervos`依赖版本 "@nervos/chain": "^0.17.10"，然后执行`npm install`或者`yarn install`
- 在命令行中直接执行`yarn add @nervos/chain`

**注意事项：**

引入`nervos.js`后，未来所有跟链交互都会通过`nervos`实例完成，我们建议在一个单独的文件中完成所有`nervos`相关的配置，示例代码如下：

```
const { default: Nervos } = require('@nervos/chain')            // 引入 Nervos 实例

  const config = require('./config')

  if (typeof window.nervos !== 'undefined') {                     // 检测当前浏览器环境 window 中是否有 nervos 实例，如果有的话，用window.nervos 中的currentProvider 实例化 Nervos
      window.nervos = Nervos(window.nervos.currentProvider);
      window.nervos.currentProvider.setHost("localhost:1337");    // 由于存在多链的情况，需要 DApp 指明当前 AppChain 的节点IP地址信息，对于单链 DApp 只需要指定一次即可。
  } else {
      console.log('No nervos? You should consider trying Neuron!')// 如果当前浏览器环境 window 中没有 nervos 实例，则需要手动提供节点IP地址，并完成实例化
      window.nervos = Nervos(config.chain);
  }
  var nervos = window.nervos

  module.exports = nervos
```

3. 配置 manifest.json
```
{
    "name": "Nervos First App",                                 // DApp 名称
    "blockViewer": "https://etherscan.io/",                     // 相应区块链浏览器的地址
    "chainSet": {                                               // DApp 所在链的信息集合
      "1": "http://121.196.200.225:1337"                        // key: chainId  value: 节点 host
    },
    "icon": "http://7xq40y.com1.z0.glb.clouddn.com/23.pic.jpg", // DApp 图标
    "entry": "index.html",                                      // DApp 入口地址
    "provider": "https://cryptape.com/"                         // DApp 提供者
}
```

建议将 mainfest.json 文件放到根目录，然后在 html 文件中声明 mainfest.json 的文件路径，示例如下：

`<link rel="manifest" href="%PUBLIC_URL%/manifest.json">`

## 步骤二、智能合约
`bytecode`和`abi`接下来会用到，将其放入`compiled.js`文件中。

通过[AppChain-Truffle-Box](https://github.com/cryptape/appchain-truffle-box/blob/master/README.md)部署合约