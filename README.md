# 冬夜来信 · Noël

[在线体验](https://pipiduck17.github.io/noel) · [查看网页代码](./index.html) · [发布记录](https://github.com/pipiduck17/noel/commits/main/)

点亮树顶星，看一根旋转的光线从上到下长成圣诞树。切换「玫瑰初雪」「琥珀流光」「松林晚钟」，可以看到浅粉星尘、香槟金礼盒和覆雪松枝三种不同的装饰。

这个仓库是 **GitHub Pages 发布仓**。`index.html` 内嵌样式、脚本、手写字 SVG 和相册清单。照片保存在 `photos/` 下，点选书本后才加载。体验手势请打开线上 HTTPS 页面。要在本机预览完整相册，将本仓库克隆到名为 `noel` 的目录，在它的上级目录运行 `python -m http.server 5173 --bind 127.0.0.1`，再访问 [本机预览](http://127.0.0.1:5173/noel)。

## 玩法

| 想做什么 | 鼠标、触控或键盘 | 开启手势后 |
| --- | --- | --- |
| 转动与缩放 | 拖动旋转，滚轮或双指缩放，双击复位 | 单手左右移动旋转 |
| 缀星成心 | 点「缀星成心」 | 双手食指弯曲在上方相接，拇指在下方相接，围成心形并短暂保持 |
| 散作繁星 | 点「散作繁星」 | 张开手掌 |
| 抽一张拍立得 | 点漂浮的书本，拖动相框可换位置 | 用食指瞄准书本，弯一下再伸直，或前探再收回 |
| 星归枝头 | 点「星归枝头」，或按 Esc 依次收起照片、返回树形 | 握拳并短暂停留 |

## 核心实现

在 `index.html` 中搜索下列函数名即可定位实现。

| 入口 | 实现方式 |
| --- | --- |
| `ChristmasArt`、`createScene` | Canvas 2D 绘制粒子、光晕、星芒和挂件，共用一张纹理图集。WebGL 批量绘制投影后的点和松针，无法启用 WebGL 时用 Canvas 2D 绘制。 |
| `filament`、`frame` | 先投影一条绕树旋转的螺旋线。点击树顶星后，按粒子高度错开显现时间，树冠先亮，树底最后亮。 |
| `point`、`heartAngle` | 每颗粒子保存树形、心形和散开三组坐标。心形曲线按弧长采样，减少尖角处堆积。切换时插值坐标，保留原来的颜色和闪烁节奏。 |
| `createHandTracker` | 点击「开启手势」才请求摄像头并加载 MediaPipe。优先读取站内 `hands-v1/`，校验并缓存下载资源。视频帧在本机处理，只在同一帧内看到双手时判断比心。关闭手势立即释放摄像头。 |
| `createAlbum` | 将指尖映射到四本书的活动区。选中书本后随机抽图，跳过损坏的图片，尽量避免连续重复。相框从书本位置浮起并轻轻漂移。 |
| `createMusic` | Web Audio 合成《平安夜》和互动音效。音乐默认开启，浏览器限制自动播放时会在首次交互后重试。右上角音符可暂停或继续。 |

未指定相册时读取默认目录，指定的 `type` 值只在匹配时切换。可在「互动指南」临时选择本机照片，刷新即恢复。**网址参数只选择相册，仓库内的照片公开可访问。** Pages 首次访问可能补上尾斜杠，页面会用 `history.replaceState` 恢复简短网址并保留参数。图片使用从 `/noel/photos/` 开始的站内路径。

## 发布到 GitHub Pages

1. **准备网页。** 在独立的源码目录运行 `node --test tests/*.cjs`、`node prepare-hands.cjs` 和 `node build.cjs --albums`。将生成的 `dist/noel/index.html` 、`hands-v1/` 与清单中对应的 `photos/` 一起同步到本仓库根目录。只提交确认可公开的文件，并核对已移出相册的文件是否仍在发布目录。
2. **本地核对。** 点亮三棵树，切换心形与散开，抽取一张照片再返回。确认页面只包含可公开的素材，检查手机竖屏下按钮是否可见。
3. **提交网页。** 在本仓库的 `main` 分支执行以下命令。若只需更新说明文档，用 `README.md` 替换文件名即可。

   ```sh
   git status --short
   git add -- index.html photos/default photos/zcn hands-v1
   git diff --cached --stat
   git commit -m "更新圣诞树网页"
   git push origin main
   ```

4. **确认发布。** 本仓库在 `Settings → Pages` 使用 `Deploy from a branch`，来源为 `main` 的 `/(root)`。推送后在 [Actions](https://github.com/pipiduck17/noel/actions) 查看部署结果。完成后打开线上页面，核对互动效果。

## 验证与回退

`?v=83bb6ab` 只改变请求网址，不能选择历史版本。要恢复某次发布，在工作区干净的 `main` 上只取回该提交的 `index.html`，再创建新提交。这样会保留 README 和之后的提交历史。

```sh
git pull --ff-only origin main
git restore --source=83bb6ab --worktree -- index.html
git add -- index.html
git diff --cached --stat
git commit -m "恢复 83bb6ab 的圣诞树网页"
git push origin main
```

如果暂存区没有变化，说明页面已经相同，无需创建提交。单独恢复 HTML 会保留已上传的相片文件和 Git 历史。部署完成后可用下面的 PowerShell 命令核对线上 HTML。将 `$ref` 设为待验证的提交，结果为 `True` 表示内容一致。

```powershell
$ref = '83bb6ab'
$expected = git rev-parse "${ref}:index.html"
$url = "https://pipiduck17.github.io/noel?check=$([guid]::NewGuid())"
$file = New-TemporaryFile
try {
    Invoke-WebRequest -Uri $url -OutFile $file.FullName
    (git hash-object --no-filters -- $file.FullName) -eq $expected
} finally {
    Remove-Item -LiteralPath $file.FullName
}
```
