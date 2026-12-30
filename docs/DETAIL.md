# WorkBuddy2API Hub

将本机运行的 workbuddy2api-hub 接入 DeepSeek Harness 0.4.0-rc.2。

## 功能

- 自动同步网关模型到 `llm-pi-ai` 的 `providers`（上下文窗口、图片输入、思考档位、倍率展示名）。
- 设置页可配置服务地址、面板密码、API Key、轮询间隔与模型勾选。
- 侧边栏底部显示主 Key 余额与今日/本周用量。
- 只读网关管理接口和 `/v1/models`，不调用写入接口。

## 使用

1. 启动本机 workbuddy2api-hub（默认 `http://127.0.0.1:8788`）。
2. 在 **设置 → WorkBuddy Hub** 填写地址与面板密码，点「测试连接」→「保存并刷新」。
3. 模型出现在 **设置 → 模型**，provider 名为 `workbuddy2api-hub`。

## 兼容性说明

- 适用 DSH `^0.4.0-rc.2`，Node.js ≥ 24.22.3。
- 配置与凭据（API Key）在 DSH 凭据库保存；路由通过 DSH 0.4 的 volatile 配置接口更新。
- 插件 HTTP 接口显式声明 `auth: anonymous`，并仅允许本机同源写操作。
