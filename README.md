# Backrooms 3D 档案地图

基于**多个独立单文件 HTML** 构建的后室（Backrooms）多层级 3D 地图项目，针对 **GitHub Pages** 部署与 **iOS / Android 主屏幕网页 App（PWA）** 体验进行了规范化设计。

## 目录结构

```text
backrooms-3d/
├── index.html                 # 导航大厅（PWA 入口、筛选卡片）
├── manifest.webmanifest       # 手机“添加到主屏幕”配置（全屏、自由横竖屏）
├── .nojekyll                  # GitHub Pages 静态资源直出标记
├── icons/                     # 桌面图标（192 / 512 / apple-touch-icon）
├── levels/                    # 所有独立后室层级 HTML
│   ├── hub.html               # 枢纽（长隧道，含跨层级门牌与 spawn 返回）
│   └── level-000.html         # Level 0 教学关卡（当前为规范占位）
├── docs/
│   ├── CONVENTIONS.md         # 完整仓库、iOS 适配、枢纽协议与三视角规范
│   └── level-template.html    # 新建层级的空白标准模板
└── README.md
```

## 部署到 GitHub Pages

1. 将本文件夹内的所有文件上传到你的 GitHub 仓库根目录（例如 `backrooms-3d`）。
2. 打开仓库页面 → **Settings** → **Pages**。
3. 在 **Build and deployment** 中，Source 选择 **Deploy from a branch**，分支选 `main`、目录选 `/ (root)`，点击 Save。
4. 等待约 1 分钟，即可通过 GitHub 给出的 `https://<用户名>.github.io/<仓库名>/` 访问。

## 添加到 iPhone 主屏幕

1. 用 Safari 打开你的 GitHub Pages 链接。
2. 点击底部 **分享** 按钮 → **添加到主屏幕**。
3. 从桌面图标打开即可享受无地址栏、灵动岛区域铺满的全屏暗色体验。
4. 需要横屏浏览时，下拉控制中心关闭「竖排方向锁定」后横拿手机即可自动适配。

## 当前进度

- [x] 仓库结构与开发规范（`docs/CONVENTIONS.md`）
- [x] 导航大厅 `index.html` 与 PWA 图标配置
- [x] 标准层级模板 `docs/level-template.html`
- [x] 枢纽长隧道协议 `levels/hub.html`（`?from=hub` / `?spawn=`）
- [ ] `levels/hub.html` 3D 长隧道正式建模
- [ ] `levels/level-000.html` 3D 场景正式建模
- [ ] `levels/level-001.html` 宜居地带
- [ ] `levels/level-002.html` 管道噩梦

详细约定请查看 [`docs/CONVENTIONS.md`](./docs/CONVENTIONS.md)。
