# PM2

## **PM2 是什么**

- **定义**：PM2（Process Manager 2）是一个 Node.js 的进程管理工具。
- **作用**：帮助我们在生产环境中管理 Node.js 应用，做到 **守护进程、负载均衡、日志管理、零停机重启**。
- **定位**：**运维部署工具**，属于前端/全栈的 **工程化与运维** 范畴。

------

## 2. **为什么需要 PM2**

- Node.js 应用本身是单进程的，挂掉就无法自动恢复。
- 生产环境中需要：
  - 应用崩溃时自动拉起（进程守护）。
  - 多核 CPU 充分利用（Cluster 模式）。
  - 日志集中管理。
  - 平滑重启，避免停机。
  - 开机自启，避免服务器重启后服务不可用。

------

## 3. **核心功能**

1. **进程守护**

   - 应用挂掉自动重启（类似 `supervisor`，但更强大）。

   ```
   pm2 start app.js
   ```

2. **集群模式（Cluster Mode）**

   - 启动多个实例，充分利用 CPU 多核，提高并发。

   ```
   pm2 start app.js -i max   # 根据 CPU 核心数自动开进程
   ```

3. **日志管理**

   - `pm2 logs` 查看应用日志。
   - `pm2 monit` 实时监控 CPU、内存。

4. **热更新（0s 停机重启）**

   - `pm2 reload` 支持零停机更新服务。

5. **配置化启动（ecosystem.config.js）**

   - 用配置文件管理多个项目/环境变量：

   ```
   module.exports = {
     apps: [
       {
         name: "my-app",
         script: "./app.js",
         instances: "max",
         exec_mode: "cluster",
         env: {
           NODE_ENV: "development",
         },
         env_production: {
           NODE_ENV: "production",
         }
       }
     ]
   }
   ```

   启动：

   ```
   pm2 start ecosystem.config.js --env production
   ```

6. **开机自启**

   - `pm2 startup` 设置开机启动。

7. **状态管理**

   - `pm2 list` 查看所有进程状态。
   - `pm2 stop <app>` 停止进程。
   - `pm2 restart <app>` 重启进程。
   - `pm2 delete <app>` 删除进程。

------

## 4. **常用命令速记**

| 功能         | 命令例子                         |
| ------------ | -------------------------------- |
| 启动应用     | `pm2 start app.js`               |
| 指定名字启动 | `pm2 start app.js --name my-app` |
| 多核启动     | `pm2 start app.js -i max`        |
| 停止应用     | `pm2 stop my-app`                |
| 重启应用     | `pm2 restart my-app`             |
| 删除应用     | `pm2 delete my-app`              |
| 查看日志     | `pm2 logs`                       |
| 实时监控     | `pm2 monit`                      |
| 保存进程列表 | `pm2 save`                       |
| 开机自启     | `pm2 startup`                    |

------

## 5. **PM2 工作原理**

- 本质上是一个 **守护进程（daemon）**，它本身常驻后台，负责管理用户的 Node.js 进程。
- **Cluster 模式**：基于 Node.js 的 `cluster` 模块，开启多个 worker 进程，共享同一个端口，提升并发能力。
- **重启策略**：监听子进程退出事件，自动重启。
- **日志收集**：stdout/stderr 重定向，统一日志管理。

------

## 6. **PM2 与其他工具的对比**

| 工具       | 作用范围            | 特点                                                   |
| ---------- | ------------------- | ------------------------------------------------------ |
| **PM2**    | Node.js 进程管理    | 专注于 Node 应用，支持集群、热重启、日志管理           |
| **Nginx**  | 反向代理 & 负载均衡 | 位于前端流量入口，负责转发、缓存、SSL 终端             |
| **Docker** | 环境隔离、容器管理  | 应用级别的打包和运行，不管 Node 进程                   |
| **K8s**    | 容器编排、服务治理  | 适合大规模微服务集群，PM2/Docker 可作为 Pod 内部运行时 |

👉 简单说：**PM2 管 Node 进程，Nginx 管流量，Docker 管环境，K8s 管集群**。

------

## 7. **常见面试题**

1. **PM2 有哪些功能？**
   - 进程守护、集群模式、日志管理、热更新、开机自启、配置化管理。
2. **PM2 如何实现零停机重启？**
   - `pm2 reload` 会先启动新进程，旧进程处理完请求再退出，实现平滑切换。
3. **PM2 与 Nginx 的区别？**
   - PM2 管理 Node 进程，Nginx 管流量入口和反向代理，通常一起配合使用。
4. **PM2 如何利用多核 CPU？**
   - `pm2 start app.js -i max` 使用 cluster 模式自动开启多个进程。
5. **生产环境部署流程怎么做？**
   - 代码拉取 → 构建打包 → 部署服务器 → `pm2 start ecosystem.config.js` → 配合 `Nginx` 反向代理 → 开机自启。