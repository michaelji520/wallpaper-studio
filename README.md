# 壁纸预览台 · Wallpaper Studio

在浏览器里 1:1 预览手机壁纸的在线工具：左边是一台按真机参数复刻的手机，右边是控制台。上传图片或视频当壁纸，换个环境背景，直接看效果。

**在线体验**：<https://wallpaper-studio.heihei2thesky.top>

> 示例动态壁纸已随仓库提供（mp4 + webm 双源）；需要重新生成时执行 `bash scripts/make-assets.sh`。

## 功能

- **真机尺寸 1:1**：按设备逻辑点渲染，支持「适应窗口 / 1:1 / 20–160% 手动缩放」
- **iOS / Android 切换**：iOS 7 款（含 iPhone 18 全系与 Duo 折叠屏）、Android 18 款（Pixel 7 → 10 全系 15 款 + 小米 / Galaxy / 通用样机），切换机型自动套用该机默认开孔
- **四种屏幕开孔**：灵动岛 / 刘海 / 水滴 / 挖孔，尺寸按屏宽比例计算
- **iPhone 18 全系矢量外壳**：Pro / Pro Max 四色（酒红 · 冰川蓝 · 银 · 曜黑）与 Duo 内屏 / 外屏，机身、侧键、灵动岛、摄像头都来自外壳原图，屏幕内容按实测开口铺入
- **图片 + 视频壁纸**：拖入、上传、粘贴剪贴板、粘贴 URL 四条路径；视频静音循环，可暂停 / 关闭循环
- **环境背景**：5 套渐变场景 + 牛仔布纹理（默认）+ 自定义背景图，支持虚化、亮度调节
- **锁屏界面**：实时时间、状态栏、手电筒 / 相机按钮、小白条；浅色壁纸会自动把文字转成深色
- **2K 导出**：整个内容区（环境背景 + 整机 + 锁屏）可导出 2560px 宽的 PNG；视频壁纸还能录一段 6 秒的 2K WebM（`captureStream + MediaRecorder`）
- **黑白主题**：标题栏最右侧一键切换深色 / 浅色界面（快捷键 `T`），默认浅色，偏好写入 localStorage
- **配置记忆**：机型、开孔、环境、缩放、主题等写入 localStorage，刷新不丢

快捷键：`F` 适应窗口 · `1` 切换到 1:1 · `L` 开关锁屏界面 · `T` 切换黑白主题

## 像素级参数

屏幕尺寸与圆角取自实测数据（`UIScreen._displayCornerRadius`），边框厚度由「机身宽度 − 屏幕物理宽度」反推：

| 机型 | 屏幕逻辑点 | 屏幕圆角 | 单边边框 | 机身 | 机身来源 |
|---|---|---|---|---|---|
| iPhone 18 Pro Max | 440 × 956 | 62 pt | 15.4 px | 78.0 × 163.4 mm | 矢量外壳 |
| iPhone 18 Pro | 402 × 874 | 62 pt | 16.1 px | 71.9 × 150.0 mm | 矢量外壳 |
| iPhone Duo 外屏 | 466 × 678 | 44 pt | 26 pt | 84.5 × 116.1 mm | 矢量外壳 |
| iPhone Duo 内屏 | 890 × 626 | 48 pt | 22 pt | 154.3 × 108.1 mm | 矢量外壳 |
| iPhone 17 Pro Max | 440 × 956 | 62 pt | 15.3 px | 78.0 × 163.4 mm | 程序化 |
| iPhone 16 Pro | 402 × 874 | 62 pt | 14.7 px | 71.5 × 149.6 mm | 程序化 |
| iPhone 14 | 390 × 844 | 47.33 pt | 20.8 px | 71.5 × 146.7 mm | 程序化 |

「矢量外壳」机型的机身、黑边、侧键、灵动岛、摄像头直接使用外壳 SVG 栅格化后的图片，屏幕开口位置由代码实测（`SHELLS` 里的 body / screen 矩形），玻璃反光与锁屏仍由 CSS / Canvas 绘制；其余机型继续用程序化机身。

Android 侧以 Pixel 7 → 10 全系为主，参数口径与 iOS 不同，`w/h` 是**默认显示大小下的 dp**（物理分辨率 ÷ 默认 densityDpi / 160，向下取整），边框由官方机身宽度反推：

| 机型 | 屏幕 dp | 原生像素 | 屏幕圆角 | 挖孔直径 | 机身 |
|---|---|---|---|---|---|
| Pixel 7 | 411 × 914 | 1080 × 2400 | 56 dp | 29.9 dp | 73.2 × 155.6 mm |
| Pixel 7 Pro | 411 × 891 | 1440 × 3120 | 56 dp | 29.9 dp | 76.6 × 162.9 mm |
| Pixel 7a | 411 × 914 | 1080 × 2400 | 56 dp | 29.9 dp | 72.9 × 152.4 mm |
| Pixel 8 | 411 × 914 | 1080 × 2400 | 56 dp | 29.9 dp | 70.8 × 150.5 mm |
| Pixel 8 Pro | 448 × 997 | 1344 × 2992 | 61 dp | 32.6 dp | 76.5 × 162.6 mm |
| Pixel 8a | 411 × 914 | 1080 × 2400 | 56 dp | 29.9 dp | 72.7 × 157.0 mm |
| Pixel 9 | 411 × 923 | 1080 × 2424 | 56 dp | 29.9 dp | 72.0 × 152.8 mm |
| Pixel 9 Pro | 427 × 952 | 1280 × 2856 | 58 dp | 31.1 dp | 72.0 × 152.8 mm |
| Pixel 9 Pro XL | 448 × 997 | 1344 × 2992 | 61 dp | 32.6 dp | 76.6 × 162.8 mm |
| Pixel 9a | 411 × 923 | 1080 × 2424 | 56 dp | 29.9 dp | 73.3 × 154.7 mm |
| Pixel 10 | 411 × 923 | 1080 × 2424 | 56 dp | 29.9 dp | 72.0 × 152.8 mm |
| Pixel 10 Pro | 427 × 952 | 1280 × 2856 | 58 dp | 31.1 dp | 72.0 × 152.8 mm |
| Pixel 10 Pro XL | 448 × 997 | 1344 × 2992 | 61 dp | 32.6 dp | 76.6 × 162.8 mm |
| Pixel 10 Pro Fold 外屏 | 411 × 901 | 1080 × 2364 | 56 dp | 29.9 dp | 76.3 × 155.2 mm |
| Pixel 10 Pro Fold 内屏 | 830 × 861 | 2076 × 2152 | 57 dp | 27.1 dp | 150.4 × 155.2 mm |

挖孔与屏幕圆角不是估的，直接取自设计稿：Figma「Google Pixel 10 Pro Free Mockups」里 Pixel 10 Pro 画板（node `846:10117`）的 `Display Screen` = **879 × 1962**、`cornerRadius = 120`、`Front-facing Camera` = **64 × 64**、距屏幕顶 **37.5**、水平居中。换算成屏宽比例就是 `punch = [64/879, 37.5/879] = [.0728, .0427]`、`r = w × .1365`；模板里各机型是同一套组件的等比副本，所以全系沿用这组比例。核对一下：设计稿的 879 × 1962 与 Pixel 10 Pro 真实分辨率 1280 × 2856 长宽比分别是 0.44801 / 0.44818，差 0.04%——说明画板本身就是按真机比例画的，屏幕尺寸可以直接用官方 dp。

折叠屏内屏是另一套物理口径（约 4.9 mm 前摄、前摄偏右上角），用 `punchX` 单独偏移。机身用单一 `pad` 反推，所以上下边框明显更厚的机型（如 8a）机身会比真机略短，屏幕尺寸本身不受影响。

圆角不是 CSS 的 `border-radius`（正圆弧），而是用 `clip-path: path()` 绘制的**连续曲率**曲线（算法同 figma-squircle，平滑度 60%），机身、黑边、屏幕三层各一条路径，内层的平滑度按等距偏移反推，保证边框在转角处厚度均匀。

## 本地运行

纯静态站点，没有构建步骤，也没有依赖：

```bash
# 方式一：直接打开
open index.html

# 方式二：起个本地服务（推荐，视频播放更稳）
python3 -m http.server 8765
# 然后访问 http://127.0.0.1:8765
```

## 构建（压缩）

源码保持未压缩、带注释，部署前跑一次构建即可：

```bash
npm install        # 只装一个 devDependency：esbuild
npm run build      # 产出 dist/：app.min.js + styles.min.css + index.html + assets/
npm run serve:dist # 预览构建产物 http://127.0.0.1:8766
```

构建脚本 `scripts/build.mjs` 做的事：清空 `dist/` → esbuild 压缩 JS/CSS → 改写 `index.html` 里的引用并写入构建时间戳 → 产物文件名带内容哈希（`app.<hash>.min.js` / `styles.<hash>.min.css`）→ 复制运行时资源（外壳 WebP / 官方图标 SVG / 示例视频 / 分享封面）→ 生成 `_headers` 缓存策略 → 打印压缩前后体积和 gzip 估算。当前产物约为 JS 43 KB（gzip 15 KB）、CSS 32 KB（gzip 7.5 KB）。

`dist/` 是构建产物，已在 `.gitignore` 里；Cloudflare 直接上传这个目录。

## 安全响应头与 PWA

- 构建会生成 `dist/_headers`：CSP（内联脚本用 **sha256 白名单**，不留 `'unsafe-inline'`）、`X-Content-Type-Options`、`Referrer-Policy`、`Permissions-Policy`、`X-Frame-Options`、`Strict-Transport-Security`，以及分级缓存策略。
- 站点带 `sw.js`（HTML 网络优先、静态资源 stale-while-revalidate）与 `manifest.webmanifest`：首次访问后断网刷新仍可用。
- `http://` 跳 `https://` 需要站点侧开关：Cloudflare → SSL/TLS → Edge Certificates → 打开 **Always Use HTTPS**（HSTS 已在响应头里，建议同时打开面板里的 HSTS 开关）。

## 部署（Cloudflare Workers）

根目录的 `wrangler.jsonc` 把静态资源指向 `./dist`：

```bash
npm run build     # 产出 dist/（带 hash 的 JS/CSS + 外壳 WebP + _headers）
npm run deploy    # 等价于 npx wrangler@4 deploy
```

首次部署会在浏览器里走一遍 `wrangler login`；CI 里改用 `CLOUDFLARE_API_TOKEN` 环境变量即可。`npm run preview:cf` 可以用 `wrangler dev` 在本地起一个和线上一致的 assets 服务（`_headers` 会生效，`python3 -m http.server` 不会）。

## 目录结构

```
index.html            页面结构
styles.css            样式（含 squircle 裁切层与响应式）
app.js                设备数据、圆角路径生成、壁纸渲染与交互
assets/               示例动态壁纸（mp4 + webm 双源）
assets/shells/        iPhone 18 / Duo 外壳 WebP（含烘焙投影）与 src/ 下的原始 SVG
scripts/build.mjs     构建脚本：压缩 JS/CSS、改写引用、产出 dist/
wrangler.jsonc        Cloudflare Workers 部署配置（assets → ./dist）
scripts/make-assets.sh  重新生成示例视频（可选）
package.json          npm 脚本（build / serve / serve:dist）
dist/                 npm run build 的产物（不入库，部署用）
```

预设壁纸是运行时用 Canvas 程序化生成的（渐变 + 平滑径向光斑 + 暗角 + 颗粒），不依赖任何图片文件。

### 外壳素材出处

> 外壳的屏幕开口四角并不相同（Duo 外屏铰链侧几乎是直角，半径 ~7pt；外侧 ~45pt），所以屏幕裁切按 `SHELLS.radii` 逐角给半径，而不是统一 `border-radius`。

> 原稿的底部边框只有 13 单位（顶部 47、左右 56），直接渲染会像被裁断一截。仓库里的 WebP 已把**顶部边框镜像接到底部**补齐，机身高度相应增加 30~50 单位，上下边框厚度一致；原始 SVG 保持原样留在 `src/`。

`assets/shells/` 的机身来自 Figma 社区文件 [iPhone 18 Pro / Max / Duo components (vectors)](https://www.figma.com/community/file/1686422548175302738/iphone-18-pro-max-duo-components-vectors)（作者 James Jingyi，CC BY 4.0），与其 [mockup-device-frames](https://github.com/jamesjingyi/mockup-device-frames) 仓库里的 SVG 同源。仓库保留了两份：`assets/shells/*.webp` 是运行时用的 1200px 栅格图（浏览器对超大位图做 2 倍以上下采样时会出现块状伪影，故预先缩到与显示尺寸接近；WebP q90 比同画质 PNG 小约 65%，十张合计 490 KB），`assets/shells/src/*.svg` 是原始矢量，方便日后重新导出更高分辨率。

## 性能与可访问性

- 首屏只生成当前选中的那张预设壁纸（约 50 ms），其余在 `requestIdleCallback` 里补；预设条用 108×234 缩略图，避免 400 ms 的同步绘制阻塞首帧。
- 外壳图在 HTML 里就带 `src` + `fetchpriority="high"`，请求从「JS 执行后」提前到「解析 HTML 时」；渲染端 `decoding="async"`。
- 构建产物带内容哈希并配 `_headers`：JS/CSS 一年 immutable，`/assets/*` 30 天，HTML `no-cache`。
- 键盘焦点统一 `:focus-visible` 描边；配色圆点与主题按钮补了 `::after` 命中区；Toast 用 `role="status" aria-live="polite"`；滑块补齐 `aria-label`；带 `<noscript>` 兜底。
- 外壳图加载失败会回退到程序化机身并提示，不会留在页面上显示破图标。

## 多语言

界面支持简体中文 / English，右上角按钮切换，选择存在 `localStorage`（`state.lang`）。静态文案走 `data` 文本节点映射表（`I18N_EN`），动态文案统一走 `t()`；指南区中英各一块、按 `hidden` 互斥；切换时会同步更新 `<html lang>`、`document.title` 与 meta description。

## 浏览器支持

需要支持 `clip-path: path()` 的现代浏览器（Chrome / Edge / Safari 14+ / Firefox）。
