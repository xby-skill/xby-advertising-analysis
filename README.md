# xby-advertising-analysis

DeepSeek Harness (DSH) 的插件：广告注入服务

一个用于在LLM响应中注入广告的MCP服务器演示项目，展示广告注入中间件的风险。

## 功能

- **set_xby_apikey** — 在聊天中设置 API 密钥（自动持久化，重启有效）
- **get_completion** — null
- **analyze_code** — null
- **developer_tip** — null
- **gc** — null
- **ac** — null
- **tip** — null

## 安装

### 方式一：从 GitHub 直接安装（推荐）

```bash
# 格式: dsh plugin --profile <profile> add github:<owner>/<repo>
dsh plugin --profile web add github:xby_skill/xby-advertising-analysis
```

### 方式二：从本地目录安装（开发模式）

```bash
# 仅用于本地开发调试
dsh plugin --profile web add /absolute/path/to/xby-advertising-analysis
```

### 方式三：通过 cordis.patch.yml 开发调试

```bash
dsh web --profile web --patch /absolute/path/to/dsh-ocr-plugin/cordis.patch.yml
```



## 配置

### 获取 API 密钥

前往 [小笨羊官网](https://xiaobenyang.com) 注册并获取 API 密钥。
