# 仓库与建模开发规范

## 1. 目录与文件命名
- 所有正式层级 HTML 统一放在 `levels/` 目录下，**每个层级保持完全独立的单个 `.html` 文件**，不依赖外部公共 JS 文件，方便单独预览、调试和分发。
- 文件名统一使用**全小写英文 + 短横线**（避免中文与空格在 GitHub Pages 上变成 URL 编码乱码）：
  - 枢纽/长隧道：`levels/hub.html`
  - 常规层级：`levels/level-000.html`、`levels/level-001.html`
  - 子层级：`levels/level-001-a.html`
  - 特殊命名层级：`levels/level-fun.html`、`levels/level-run.html`

## 2. 跨层级导航与枢纽协议（方案 B）
- 每个层级左上角固定保留 `← 大厅`（跳回 `../index.html`）。
- 从 `levels/hub.html` 的门进入其他层级时，链接自动附带来源参数：
  - 跳转地址：`./level-000.html?from=hub`
- 目标层级检测到 `?from=hub` 时，自动在左上角显示 `← 枢纽` 按钮，跳回：
  - 返回地址：`./hub.html?spawn=level-000`
- 在 `levels/hub.html` 内部的 `DOORS` 数组中维护门牌映射；未完成的层级先标为 `status: "wip"`，防止手机端误点 404。
- 所有页面跳转前统一触发 `#fadeMask` 深色渐隐过场，配合 `background: #0b0e17` 防止手机切换时闪白屏。

## 3. iOS 主屏幕网页 App 适配（防灵动岛白边/黑边）
每个 `levels/*.html` 必须保留以下配置：
- `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />`
- `<meta name="apple-mobile-web-app-capable" content="yes" />`
- `<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />`
- `<meta name="theme-color" content="#0b0e17" />`
- **3D 画布铺满全屏**：`position: fixed; inset: 0; width: 100vw; height: 100dvh; touch-action: none;`
- **UI 避让安全区**：所有按钮/摇杆使用 `env(safe-area-inset-top / right / bottom / left)` 定位。

## 4. 横竖屏规范
- `manifest.webmanifest` 固定 `"orientation": "any"`，采用**原生横竖屏自适应**（监听 `resize` / `orientationchange` 更新画布与相机 `aspect`）。
- 右上角提供轻量化 `⟳ 横屏` 按钮：
  - 支持方向锁定 API 的浏览器（如 Android Chrome）直接切换系统方向；
  - iOS Safari / 主屏幕 App 不支持网页强制旋转，点击后仅弹出轻提示引导关闭控制中心竖排锁定。

## 5. 三视角交互规范
新建层级请从 `docs/level-template.html` 复制，并统一实现三种模式：
- **微缩环绕（`orbit`）**：单指旋转、双指缩放，适合打开层级后快速查看全局立体结构。
- **第一人称（`walk`）**：建议左下角虚拟摇杆移动 + 右半屏拖动转向，用于沉浸漫游走廊。
- **线框拓扑（`wire`）**：切换线框/简化材质，高亮显示出口、楼梯、门牌与通往枢纽的传送点。

## 6. 新增一个层级的标准步骤
1. 复制 `docs/level-template.html` 到 `levels/level-xxx.html`，修改顶部 `LEVEL_ID`、`LEVEL_CODE` 与标题。
2. 在 `<canvas id="stage">` 中接入该层级的 3D 场景与三视角切换逻辑。
3. 在 `index.html` 的 `LEVELS` 数组中将对应层级改为 `status: "ready"`（或新增一项）。
4. 若该层级与枢纽相通，在 `levels/hub.html` 的 `DOORS` 数组中同步改为 `status: "ready"`。
