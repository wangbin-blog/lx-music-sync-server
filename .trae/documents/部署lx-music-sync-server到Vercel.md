# 部署lx-music-sync-server到Vercel的计划

## 1. 项目分析
- 这是一个基于WebSocket的同步服务器，使用Node.js和TypeScript开发
- 项目使用文件系统存储数据和日志
- 项目监听固定端口（默认为9527）
- 项目支持环境变量配置

## 2. Vercel环境特点
- 无服务器平台，函数冷启动
- 不支持持久化文件存储
- 支持WebSocket，但需要特殊配置
- 提供PORT环境变量
- 要求服务器绑定到0.0.0.0

## 3. 部署步骤

### 3.1 创建Vercel配置文件
- 创建`vercel.json`文件，配置WebSocket支持和路由

### 3.2 修改代码以适应Vercel环境
- 修改`src/index.ts`文件：
  - 确保服务器监听Vercel提供的PORT环境变量
  - 确保服务器绑定到0.0.0.0而不是127.0.0.1
  - 修改数据存储路径，避免使用本地文件系统
  - 修改日志存储路径，避免使用本地文件系统

### 3.3 配置依赖和脚本
- 确保package.json中有正确的build和start脚本
- 确保依赖项正确配置

### 3.4 处理数据存储和日志
- 由于Vercel不支持持久化文件存储，我们需要：
  - 对于数据存储：暂时使用内存存储（不推荐用于生产环境，后续可考虑外部数据库）
  - 对于日志：输出到控制台，由Vercel处理

### 3.5 构建和部署
- 确保项目可以正确构建
- 配置Vercel部署

## 4. 具体修改内容

### 4.1 创建vercel.json文件
```json
{
  "version": 2,
  "builds": [
    {
      "src": "index.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "index.js"
    }
  ],
  "env": {
    "NODE_ENV": "production"
  }
}
```

### 4.2 修改src/index.ts文件
- 将绑定IP从127.0.0.1改为0.0.0.0
- 确保使用PORT环境变量
- 修改数据和日志存储路径

### 4.3 修改src/server/server.ts文件
- 确保WebSocket服务器正确处理Vercel环境

## 5. 注意事项
- Vercel的无服务器特性意味着每次请求都会冷启动，可能影响性能
- 无持久化存储意味着数据会在每次部署后丢失，不适合生产环境
- WebSocket连接在Vercel上有一定的限制

这个计划将帮助我们将项目部署到Vercel上，同时考虑到Vercel环境的限制。