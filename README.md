# 云启科技 SaaS企业官网 Demo

## 部署到 Cloudflare Pages

### 方式一：通过 Cloudflare Dashboard 连接 GitHub 仓库

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com)
2. 进入 **Workers & Pages** → **创建应用程序** → **Pages**
3. 选择 **连接到 Git**
4. 授权并选择 `dlldsys/cloudqitech-website` 仓库
5. 配置构建参数：
   - **框架预设**：无 (None)
   - **构建命令**：留空
   - **构建输出目录**：`/` (根目录)
6. 点击 **保存并部署**

### 方式二：使用 Wrangler CLI

```bash
npm install -g wrangler
wrangler login
wrangler pages deploy . --project-name=cloudqitech-website
```

## 本地预览

直接双击 `index.html` 在浏览器中打开即可。

## 技术栈

- HTML5 + Tailwind CSS v3 (CDN)
- Font Awesome 6.5 (CDN)
- Google Fonts: Noto Sans SC
- 原生 JavaScript，无第三方 JS 库

## 功能模块

| 模块 | 说明 |
|------|------|
| 导航栏 | 固定导航 + 二级下拉 + 搜索 + 暗色模式 + 移动端侧滑 |
| 首屏轮播 | 3张Banner + 自动播放 + 浮动光斑 + 手动切换 |
| 企业简介 | 4优势卡片 + 数字统计动画 + 发展历程时间轴 |
| 产品中心 | 4分类标签 + 6款产品 + 3D倾斜 + 详情弹窗 |
| 成功案例 | 5行业筛选 + 10个案例 + hover遮罩 + 详情弹窗 |
| 新闻资讯 | 8篇新闻 + 置顶标红 + 全文弹窗 |
| 核心团队 | 6位成员 + hover经历展示 |
| 客户合作 | 品牌LOGO无限滚动 |
| 优势服务 | 6格服务卡片 |
| 留言表单 | 实时校验 + 成功弹窗 |
| 联系我们 | 地图占位 + 联系信息 + 微信二维码 |
| Footer | 四栏布局 + 社交图标 + 隐私协议弹窗 |
| 悬浮工具栏 | 客服 + 电话 + 微信 + 返回顶部 |

## 修改指南

| 修改项 | 位置 |
|--------|------|
| 企业名称 | JS `const COMPANY` + HTML文本 |
| 产品数据 | JS `products` 数组 |
| 案例数据 | JS `cases` 数组 |
| 新闻数据 | JS `newsData` 数组 |
| 团队数据 | JS `teamData` 数组 |
| 联系方式 | HTML 联系我们板块 + Footer |
| 主色调 | CSS `:root` → `--c-primary` |
| 配色切换 | `<html data-theme="gray">` 启用商务灰 |

## License

MIT
