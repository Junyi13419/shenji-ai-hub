# 神机 SHENJI 部署操作文档

本文档描述如何将本站点部署到 GitHub Pages，实现在线访问。站点为纯静态，无需构建、无需后端。

## 一、部署前准备

- 一个 GitHub 账号
- 已克隆或准备好本仓库（`shenji-pages-repo`）
- 如使用自定义域名，需提前在 DNS 服务商将域名解析到 GitHub Pages

## 二、推送代码到 GitHub

1. 在 GitHub 创建仓库（或复用已有仓库，如 `shenji-ai-hub`）
2. 关联远程仓库并推送：

```bash
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

## 三、开启 GitHub Pages

1. 进入仓库 **Settings** → 左侧 **Pages**
2. **Source** 选择 **Deploy from a branch**
3. **Branch** 选择 `main`，**Directory** 选择 `/ (root)`
4. 点击 **Save**
5. 等待 1-2 分钟自动构建，顶部出现绿勾后，访问页面提示的站点地址

## 四、自定义域名配置

仓库根目录已包含 `CNAME` 文件，内容为 `shenji4131.cc.cd`。

1. 在 DNS 服务商为域名添加解析：将 `shenji4131.cc.cd`（或你的域名）的 A 记录指向 GitHub Pages 的 IP 地址：
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
2. 等待 DNS 生效（通常几分钟到数小时）
3. 回到仓库 **Settings → Pages**，在 **Custom domain** 中填写域名并保存
4. 勾选强制 HTTPS（GitHub 会自动配置证书）

> 注意：修改域名时同步修改仓库中的 `CNAME` 文件并提交推送。

## 五、本地预览（部署前自测）

```bash
# Python
python -m http.server 8000

# Node
npx serve .
```

- 主站：`http://localhost:8000/app.html`
- 数据大屏：`http://localhost:8000/index.html`

## 六、常见问题

| 问题 | 处理 |
| --- | --- |
| 页面 404 | 确认 Pages 分支与目录为 `main` + `/ (root)`；确认已推送最新代码 |
| 页面样式丢失 | 确认 `style.css` 已随仓库推送；GitHub Pages 不会经过 Jekyll 处理（`.nojekyll` 已含） |
| 自定义域名不生效 | 检查 DNS 解析是否生效；检查 `CNAME` 内容与 Pages 设置是否一致 |
| 修改后线上未更新 | GitHub Pages 构建有延迟，稍等 1-2 分钟刷新；可加查询参数绕过缓存 |

## 七、目录说明

| 文件 | 作用 |
| --- | --- |
| `app.html` | 主站入口 |
| `app.js` | 主站逻辑（资源、账户、积分、推广、路由） |
| `style.css` | 主站样式 |
| `index.html` | 数据大屏 |
| `data.json` | 大屏数据源 |
| `CNAME` | 自定义域名 |
| `.nojekyll` | 关闭 Jekyll 处理 |
