# SGA AI Course Pages

这是 [SGA AI 课程](https://github.com/AlataChan/SGA_AI_Course_Pages) 的静态展示页面仓库。

## 部署指南 (Zeabur)

本仓库专为静态部署设计，推荐使用 **Zeabur** 进行部署，以获得极佳的访问速度和自动 HTTPS 支持。

### 部署步骤

1. **登录 Zeabur**：访问 [Zeabur Dashboard](https://dash.zeabur.com/) 并使用 GitHub 账号登录。
2. **创建项目**：点击 "Create Project" 创建一个新项目。
3. **新建服务**：
    * 点击 "Deploy New Service"。
    * 选择 "Git" -> 选择 GitHub 仓库 **`SGA_AI_Course_Pages`**。
4. **配置服务 (关键步骤)**：
    * 服务创建后，点击该服务进入设置页面。
    * 找到 **Settings** -> **Watch Paths** 或 **Build** 相关设置。
    * **Root Directory (根目录)**：设置为 `pages`。
        * *注意：这一步非常重要，确保访问域名时直接显示主页，而不是 `404` 或目录列表。*
5. **绑定域名**：
    * 在 "Domain" 选项卡中，生成一个免费的 `*.zeabur.app` 域名，或绑定您的自定义域名。

### 预览

部署成功后，您应该能看到全新的 Fresh Pop 风格课程主页，并能流畅跳转到 Week 1 课程详情。
