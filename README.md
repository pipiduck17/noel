# 冬夜来信 · Noël

[在线体验](https://pipiduck17.github.io/noel) · [查看网页代码](./index.html) · [发布记录](https://github.com/pipiduck17/noel/commits/main/)

轻点树顶星，看旋转的光线从上到下点亮圣诞树。电脑上把鼠标移到星星旁，光标会变成一支小魔法棒。手机上直接轻点星星就能施法。

进入页面后，《平安夜》音乐盒默认开启。如果浏览器拦截了自动播放，轻点树顶星就会再次尝试播放。右上角的音符可以暂停或继续音乐。

## 三棵树，三句祝福

| 主题 | 圣诞树装饰 | 标题下的祝福 |
| --- | --- | --- |
| 玫瑰初雪（粉） | 浅粉星尘、切面水晶爱心、银白光带 | 诞诞的，就会顺顺的🎀 |
| 琥珀流光（金） | 香槟金蝴蝶结、珍珠链、象牙白礼盒 | 鸡公煲鸡公煲，经过我的胃🎄 |
| 松林晚钟（绿） | 覆雪松枝、银白与浅金挂球、冰晶星芒 | 愿望已经报上去了，剩下的交给圣诞老人🎅 |

默认进入「玫瑰初雪」。轻点主题名即可换树，祝福语也会一起切换。再点树顶星就能重新施法。

## 玩法

树亮起后，可以直接点下方的按钮。想用手势时，点击「开启手势」，允许摄像头访问，等预览窗口提示你把手放入画面。

| 想做什么 | 鼠标、触控或键盘 | 开启手势后 |
| --- | --- | --- |
| 转动与缩放 | 拖动旋转，滚轮或双指缩放，双击复位 | 单手左右移动旋转 |
| 缀星成心 | 点「缀星成心」 | 双手食指向内弯曲，在上方相接，两根拇指在下方相接，保持约 0.3 秒 |
| 散作繁星 | 点「散作繁星」 | 张开手掌 |
| 抽一张拍立得 | 点漂浮的书本，拖动相框可换位置 | 伸出食指瞄准书本，光圈亮起后轻弯一下再伸直，或向镜头轻点再收回 |
| 星归枝头 | 点「星归枝头」，或按 Esc 依次收起照片、返回树形 | 握拳并短暂停留 |

### 首次使用手势

- 打开网页时，先显示树顶星和光线，再分批生成粒子。相册照片在点选书本后加载。
- 手机上点亮树时会先准备两个小脚本。点击「开启手势」才会请求摄像头权限并下载模型和运行文件。手机版优先使用轻量模型，两份压缩文件合计约 6.45 MB。已有原版缓存会直接复用。
- 食指选照片时保持手掌不动，光圈亮起后轻弯食指稍停一下。看到书本周围的圆圈旋转时，照片正在加载。短暂漏掉一帧也能保留选中的书本。
- 如果比心没有触发，请让两只手都完整出现在预览里，食指与拇指之间留出心形空隙。单根食指只用于选照片。

## 核心实现

这是 GitHub Pages 发布仓。样式、脚本、手写字和相册清单内嵌在 [index.html](./index.html) 中。搜索下列函数名即可定位实现。

| 入口 | 实现方式 |
| --- | --- |
| `ChristmasArt`、`createScene` | Canvas 2D 绘制粒子、光晕、星芒和挂件，共用一张纹理图集。WebGL 批量绘制投影后的点和松针，无法启用 WebGL 时用 Canvas 2D 绘制。 |
| `filament`、`frame` | 先投影一条绕树旋转的螺旋线。点击树顶星后，按粒子高度错开显现时间，树冠先亮，树底最后亮。 |
| `point`、`heartAngle` | 每颗粒子保存树形、心形和散开三组坐标。心形曲线按弧长采样，减少尖角处堆积。切换时插值坐标，保留原来的颜色和闪烁节奏。 |
| `createHandTracker` | 并行加载并校验手势资源，支持缓存。轻量模型不可用时尝试原版。视频帧在本机处理，只在同一帧内看到双手时判断比心。关闭手势立即释放摄像头。 |
| `createAlbum` | 将指尖映射到四本书的活动区。选中书本后随机抽图，跳过损坏的图片，尽量避免连续重复。相框从书本位置浮起并轻轻漂移。 |
| `createMusic` | 通过 Web Audio 在浏览器中合成《平安夜》的旋律、伴奏和互动音效。 |

未指定相册时读取默认目录，指定的 `type` 值只在匹配时切换。可在「互动指南」临时选择本机照片，刷新即恢复。**网址参数只选择相册，仓库内的照片公开可访问。** Pages 首次访问可能补上尾斜杠，页面会用 `history.replaceState` 恢复简短网址并保留参数。图片使用从 `/noel/photos/` 开始的站内路径。

## 本地预览

将本仓库克隆到名为 `noel` 的文件夹。在它的上级目录运行 `python -m http.server 5173 --bind 127.0.0.1`，再访问 [本机预览](http://127.0.0.1:5173/noel)。在手机上体验摄像头手势时，请打开[线上 HTTPS 页面](https://pipiduck17.github.io/noel)。

## 发布到 GitHub Pages

1. **准备网页**　在独立的源码目录运行 `node --test tests/*.cjs`、`node prepare-hands.cjs` 和 `node build.cjs --albums`。将 `dist/noel/` 下的 `index.html`、`hands-v1/` 与清单对应的 `photos/` 同步到发布仓根目录。核对图片是否都可以公开，并检查发布目录是否残留已从相册移出的旧照片。
2. **本地核对**　切换三个主题，核对上表中的祝福、音乐开关和手机排版。点亮后切换心形与散开，抽取一张照片，再返回树形。
3. **提交网页**　在发布仓的 `main` 分支执行以下命令。仅更新文档时跳过打包与复制，只暂存 `README.md`。

   ```sh
   git status --short
   git -c core.autocrlf=false add -- index.html photos/default photos/zcn hands-v1
   git diff --cached --stat
   git commit -m "更新圣诞树网页"
   git push origin main
   ```

4. **确认发布**　在 `Settings → Pages` 使用 `Deploy from a branch`，来源为 `main` 的 `/(root)`。推送后到 [Actions](https://github.com/pipiduck17/noel/actions) 核对本次提交对应的部署记录，再打开线上页面验证。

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
