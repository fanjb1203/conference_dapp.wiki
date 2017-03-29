1.项目根目录下安装npm install web3和npm install truffle-contract
2.sign.js 
  2.1.使用第一个账户测试签名
  2.2.签名的数据abc生成哈希串
3.产生签名后的数据
  contracts/Decode.sol
  直接复制到http://ethereum.github.io/browser-solidity/#version=soljson-v0.4.10+commit.f0d539ae.js
  替换decode（产生签名后的数据）和ecrecoverDecode内的（签名的数据abc生成哈希串）数据，点击decode方法，查看公钥地址是否一样
执行node sign.js可以输出：账户公钥，签名的数据生成哈希串，签名数据
