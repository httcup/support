# 群留言 · wecom-note

一个极简的留言页：输入文字，点击发送，内容就会通过**企业微信群机器人 Webhook** 推送到群里。

## 在线体验

https://httcup.github.io/wecom-note/

## 使用

1. 打开页面，在输入框里写下要推送到群里的内容
2. 点击「发送」（或按 `Ctrl / ⌘ + Enter`）
3. 消息会立刻出现在企业微信群里，页面下方的「最近发送」会保留最近 12 条记录（仅存于本机浏览器）

## 想换成自己的机器人？

编辑 `index.html` 里的这一行，把 `key` 换成你自己群机器人的 Webhook key：

```js
var WEBHOOK = 'https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=你的KEY';
```

企业微信群机器人获取方式：群聊右上角 → 群机器人 → 添加机器人 → 复制 Webhook 地址。

## 实现说明

- 纯静态单文件，无构建、无依赖，直接由 GitHub Pages 托管
- 企业微信 Webhook 接口不返回 CORS 响应头，所以页面用 `fetch(..., { mode: 'no-cors' })` + `Content-Type: text/plain` 发出「简单请求」，服务端照常解析 JSON 并推送消息
- 由于响应是不透明的，浏览器读不到 `errcode`，页面只能确认「请求已提交」；如果群里没收到，请检查 Webhook 是否失效、机器人是否被移出群
- 文本消息上限 2048 字节（UTF-8，一个汉字约 3 字节），页面会实时统计并拦截超长内容

## 安全提醒

Webhook 的 `key` 写在前端页面里，任何能打开这个页面的人都可以向群里发消息。请勿把此页面用于敏感群，或定期在企业微信里重置机器人 Webhook。
