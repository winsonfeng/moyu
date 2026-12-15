# 池塘美术来源

## 素材权属

本项目当前发行两个场景：**仙池云雾**与**鱼跃龙门**。两处场景的底图插画、循环视频均为**项目方原创的 AIGC（AI 生成）作品**，由本项目独立创作并持有使用权，不来自任何第三方插画师或既有作品。荷叶、荷花、花苞等植物贴图已改为**纯代码程序化绘制**，不再从任何原画裁切。锦鲤、乌龟、蝴蝶、蜻蜓、螃蟹、水波、焦散、雨雪等由代码绘制。环境音的来源与授权见 [assets/audio/SOURCES.md](audio/SOURCES.md)，其中 CC BY 4.0 素材的署名必须随发布保留。

> 商业发行提示：AIGC 素材的权属在不同司法辖区可能有不同规定。上架前应确认所用生成工具的服务条款允许商业使用，并按平台要求如实标注 AI 生成内容。

## 资源文件

- 底图：`assets/pond-xian-runtime.png`、`assets/pond-dragon-runtime.png` 为 3840×2160 无损 PNG，是各自场景的唯一权威静态底图；更高分辨率版本已移除。
- 循环视频：`assets/xian-scene.mp4`、`assets/dragon-scene.mp4` 为两处场景的动态水面底图；`file://` 页面因跨域限制，另有 `assets/xian-video.js`、`assets/dragon-video.js` 内嵌的同源 data URL 副本，按需加载。
- 离线底图：`assets/pond-bed.js` 是把 4K 底图以 JPEG q90 编码的内嵌版本（约 10MB），仅 `file://` 页面（双击打开、macOS、Wallpaper Engine）加载；http(s) 页面直接读无损 PNG。Android 由 `scripts/prepare-mobile.py` 缩到 2560×1440 以控制内存与包体积。
- 天气面板缩略图：`assets/pond-xian-thumb.jpg`、`assets/pond-dragon-thumb.jpg`，320×180，避免为预览重复解码完整图片。
- 漂浮花叶：`assets/drifting-flora.png` 与 `drifting-flora.json` 从本项目原创底图的水域提取，为透明图集与坐标；移走后露出的底色用局部修补，遮罩保护岸线与石头。
- 图标：`assets/app-icon.png`（1024px 主图）、`assets/menu-icon.png`（macOS 菜单栏锦鲤）、`assets/favicon.svg`（网页标签）由 `scripts/make-icon.py` 与手写 SVG 生成，深墨金青配色，文字「仙池」。

## 场景标注

- 岸线与露出水面的石头在 `core.js` 的 `POND_MAPS` 中以归一化坐标标注；`POND_MAP` 为兼容别名。
- 鱼的活动、鱼食散落与漂移、点击投喂共用这份水域边界，通过渲染器的 `imageToScreen` 跟随窗口裁切与竖屏旋转。
- 花朵、花瓣和螃蟹栖息位置在 `scene.js` 中按当前底图标注。标注尺度固定为 2560×1440，运行底图统一为 3840×2160；仅缩放同一画面不需要改标注，改变构图则需同步更新 `POND_MAPS` 与 `scene.js`。

## 绘制与渲染

- 荷花、荷叶、花苞、莲蓬由 `art.js` 中的程序化贴图绘制，无外部图片依赖。
- 水面独立漂浮的花朵、花瓣与落叶从原创底图提取为透明图集，启动时仅解码一次并复用。
- 水面涟漪限制为两处主要波纹，动态水波最多接受两处短暂扰动并快速衰减；植物随水波、风浪和雨滴摆动，保留贴近水面的接触阴影。
- 鱼影、水波、阳光焦散、风浪、波光、云影与天气由 WebGL 着色器生成。

`npm run build` 或各平台构建脚本会验证现有底图并生成缩略图与内嵌数据；可用 `PYTHON` 指定带 Pillow 的 Python 解释器。
