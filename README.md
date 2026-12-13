# 冬夜来信 · Noël

[在线体验](https://pipiduck17.github.io/noel/) · [查看单文件网页](./index.html) · [发布记录](https://github.com/pipiduck17/noel/commits/main/)

点亮树顶星，看一根旋转的光线从上到下长成圣诞树。切换「玫瑰初雪」「琥珀流光」「松林晚钟」，可以看到浅粉星尘、香槟金礼盒和覆雪松枝三种不同的装饰。

这个仓库是 **GitHub Pages 发布仓**。`index.html` 内嵌样式、脚本、手写字 SVG 和 6 张冬日样片。直接在浏览器打开即可使用鼠标和触控。体验手势请打开线上 HTTPS 页面，或在安装了 Python 3 的电脑上从仓库根目录运行 `python -m http.server 5173 --bind 127.0.0.1`，再访问 [本机预览](http://127.0.0.1:5173/)。

## 玩法

| 想做什么 | 鼠标、触控或键盘 | 开启手势后 |
| --- | --- | --- |
| 转动与缩放 | 拖动旋转，滚轮或双指缩放，双击复位 | 单手左右移动旋转 |
| 缀星成心 | 点「缀星成心」 | 双手指尖相接，或单手用拇指和食指交叉比心 |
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
| `createHandTracker` | 启用时才联网加载 MediaPipe Hand Landmarker 并申请摄像头权限。根据手部关键点识别姿势，短暂保持后再切换形态。视频帧在本机处理。 |
| `createAlbum` | 将指尖映射到四本书的活动区。选中书本后随机抽图，跳过损坏的图片，尽量避免连续重复。相框从书本位置浮起并轻轻漂移。 |
| `createMusic` | Web Audio 合成《平安夜》和互动音效，右上角音符控制播放。 |

公开版的默认相册内嵌 6 张样片，`?type=zcn` 对应的相册留空。可在「互动指南」临时选择本机照片，刷新即恢复。**网址参数不能限制访问，写进公开网页的照片任何人都能读取。**

## 发布到 GitHub Pages

1. **准备网页。** 直接修改本仓库的 `index.html`，或在独立的源码目录运行 `node --test tests/poses.cjs tests/album.cjs` 和 `node build.cjs`，将 `dist/index.html` 复制到本仓库根目录。源码命令只在有这些脚本的目录执行。
2. **本地核对。** 点亮三棵树，切换心形与散开，抽取一张照片再返回。确认页面只包含可公开的素材，检查手机竖屏下按钮是否可见。
3. **提交网页。** 在本仓库的 `main` 分支执行以下命令。若只需更新说明文档，用 `README.md` 替换文件名即可。

   ```sh
   git status --short
   git add -- index.html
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

如果暂存区没有变化，说明页面已经相同，无需创建提交。部署完成后可用下面的 PowerShell 命令核对线上 HTML。将 `$ref` 设为待验证的提交，结果为 `True` 表示内容一致。

```powershell
$ref = '83bb6ab'
$expected = git rev-parse "${ref}:index.html"
$url = "https://pipiduck17.github.io/noel/?check=$([guid]::NewGuid())"
$file = New-TemporaryFile
try {
    Invoke-WebRequest -Uri $url -OutFile $file.FullName
    (git hash-object --no-filters -- $file.FullName) -eq $expected
} finally {
    Remove-Item -LiteralPath $file.FullName
}
```
