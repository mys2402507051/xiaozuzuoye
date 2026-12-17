# 自贸港跨境商品溯源系统（小组作业）

基于联盟链的跨境商品溯源系统：商品建档、单证存证、流转上链、扫码溯源验真，支持多角色协同与全网节点同步。

## 功能概览

- **联盟链节点监控**：节点状态、区块高度、P2P 邻居、账本区块浏览，支持一键触发全网同步
- **跨境流转与存证**：商品建档、单证上传存证（文件指纹上链）、按角色提交流转事件并签名上链
- **扫码溯源与验真**：按溯源码查询完整流转时间轴，逐条校验签名有效性与单证指纹一致性

## 目录结构

```
blockchain/   联盟链节点：区块、链校验、P2P 广播、节点 HTTP 服务、上链入口
backend/      业务后端：商品/单证/溯源/节点接口，角色私钥管理与签名验签
frontend/     Vue 3 + Vite + Element Plus 前端（三个页面）
```

## 运行方式

启动三个链节点（终端 1~3）：

```bash
cd blockchain
node index.js --juese gongyingshang --p2p 2727 --api 3001 --peers 127.0.0.1:2728,127.0.0.1:2729
node index.js --juese wuliu        --p2p 2728 --api 3002 --peers 127.0.0.1:2727,127.0.0.1:2729
node index.js --juese haiguan      --p2p 2729 --api 3003 --peers 127.0.0.1:2727,127.0.0.1:2728
```

启动后端（4000）：

```bash
cd backend
npm install
node index.js
```

启动前端（5173）：

```bash
cd frontend
npm install
npm run dev
```

浏览器打开 http://127.0.0.1:5173

## 技术栈

- 区块链：Node.js 实现区块结构、哈希与工作量校验、P2P 广播、JSON 文件账本
- 后端：Express + 文件存储 + 椭圆曲线签名与验签
- 前端：Vue 3 + Vue Router + Element Plus + Vite
- 界面：翡翠绿 + 琥珀金主题，毛玻璃卡片、响应式侧边栏
