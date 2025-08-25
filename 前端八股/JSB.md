# JSB

## 1. **JSBridge 是什么**

- **定义**：JSBridge（JavaScript Bridge）是一种 **桥接机制**，用于在 **WebView 中运行的 JavaScript 和 Native（iOS/Android）代码之间通信**。
- **应用场景**：Hybrid App（半原生半 H5），比如微信内置浏览器、支付宝、抖音、京东的 H5 页面。
- **作用**：
  - **JS 调用 Native**（例如调用相机、扫码、定位、支付）。
  - **Native 调用 JS**（例如页面回调、数据传输、事件通知）。

👉 一句话：**JSBridge 是连接 Web 和原生的一座桥梁**。

------

## 2. **为什么需要 JSBridge**

1. H5 页面运行在 **WebView** 中，受限于浏览器环境，无法直接调用系统能力（如相机、蓝牙）。
2. Native 代码有系统级能力，但不方便快速迭代。
3. **JSBridge = Web 与 Native 的中间层**，既保证了 **H5 的灵活性**，又能 **调用系统能力**。

------

## 3. **JSBridge 的实现原理**

主要有 **两种方向**：

### （1）JS → Native

几种常见实现方式：

1. **URL Scheme 拦截**（早期方案）
   - JS 创建一个 `iframe` 或 `window.location = "myapp://xxx"`。
   - Native 拦截 URL 并解析参数，然后执行对应逻辑。
   - 缺点：效率低、无法返回复杂数据。
2. **Prompt/Alert 拦截**（Android 常见）
   - JS 调用 `prompt('method:xxx')`。
   - Native 重写 WebView 的 `onJsPrompt` 方法，拦截并解析。
3. **注入对象（JavascriptInterface / WKScriptMessageHandler）**（现代方案）
   - Android：`addJavascriptInterface` 注入一个对象到 JS 全局。
   - iOS：使用 `WKUserContentController.addScriptMessageHandler`。
   - JS 可以直接调用 Native 提供的方法，比较高效。

------

### （2）Native → JS

1. **直接执行 JS**
   - Android：`webView.evaluateJavascript("jsFunc()")`。
   - iOS：`webView.evaluateJavaScript("jsFunc()")`。
2. **回调机制**
   - JS 发起请求时传入 callbackId。
   - Native 处理完毕后再调用 `window.callback[callbackId](result)`。

------

## 4. **JSBridge 的通信过程（完整链路）**

1. **JS 调用 Native**：

   ```
   JSBridge.invoke('getLocation', { city: 'shanghai' }, function(res) {
     console.log(res.lat, res.lng);
   });
   ```

   - `invoke` 封装：生成唯一请求 ID → 调用 Native → 存储回调。

2. **Native 执行逻辑**：

   - Native 收到 `getLocation` → 调用系统 API → 得到结果。

3. **Native 调用 JS 回调**：

   - 通过 `evaluateJavascript` 调用 JS 的 callback → 返回结果。

------

## 5. **JSBridge 的特点**

- **异步通信**：通常基于回调函数。
- **双向调用**：JS 可以调 Native，Native 也能调 JS。
- **跨平台**：需要在 Android/iOS 分别实现。
- **安全问题**：需要鉴权，否则可能被恶意 JS 调用系统功能。

------

## 6. **JSBridge 常见应用**

- 调用摄像头、相册
- 获取定位信息
- 唤起支付（微信支付、支付宝）
- 文件下载/上传
- 获取设备信息（IMEI、系统版本）
- H5 与 Native 页面跳转

------

## 7. **JSBridge 面试高频问题**

1. **JSBridge 的实现原理？**
    👉 通过 URL Scheme、Prompt 拦截、对象注入来实现 JS 调用 Native；通过 `evaluateJavascript` 实现 Native 调用 JS。
2. **JSBridge 的优缺点？**
   - 优点：混合开发，兼顾 H5 的灵活和 Native 的能力。
   - 缺点：需要维护双端 SDK，安全性问题较大，版本兼容难。
3. **如何设计一个通用的 JSBridge？**
   - 采用 **统一的调用协议**（method + params + callbackId）。
   - Native 维护一个方法注册表，按 method 分发。
   - 支持 **异步回调**。
4. **如何保证 JSBridge 的安全性？**
   - 方法白名单（限制可调用的方法）。
   - 权限校验（比如登录态、签名校验）。
   - 参数校验，避免恶意注入。
5. **JSBridge 和 WebViewJavascriptBridge 的区别？**
   - WebViewJavascriptBridge 是一个开源库（iOS/Android），帮你封装了 JSBridge。
   - JSBridge 是通用概念，WebViewJavascriptBridge 是它的实现之一。

------

## 8. **总结一句话**

👉 **JSBridge 是 Hybrid App 的关键组件，用于打通 H5 和 Native 的双向通信。原理主要是 URL Scheme 拦截、对象注入，核心点是消息协议设计、回调管理和安全防护。**