# 移动智能终端安全隐私简报

这是一个移动安全领域的H5简报页面。

## 预览效果

直接在浏览器中打开 `index.html` 即可预览。

## 发布到 GitHub Pages

### 方法一：使用 GitHub 网页（推荐）

1. 创建一个新的 GitHub 仓库，命名为 `mobile-security-briefing`
2. 将此文件夹内容推送至仓库
3. 进入仓库 Settings → Pages
4. Source 选择 "main branch"
5. 等待部署完成即可访问

### 方法二：使用命令行

```bash
# 1. 安装 GitHub CLI
brew install gh

# 2. 登录 GitHub
gh auth login

# 3. 创建仓库
gh repo create mobile-security-briefing --public --source=. --push

# 4. 启用 Pages
gh repo edit mobile-security-briefing --enable-pages=main
```

## 内容更新

如需更新内容，直接编辑 `index.html` 文件即可。

## 自动发布

如需自动化发布，可以配置 GitHub Actions。
