# 开发与验证

**入口只有 [YES-NO.html](../YES-NO.html)。** 下载后直接用浏览器打开。需要在本机检查剪贴板、下载等浏览器权限行为时，在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，访问 `http://127.0.0.1:8000/YES-NO.html`。发布并不需要这个服务器。

## 在哪里改

| 任务 | 在单文件里搜索 | 注意 |
| --- | --- | --- |
| 中英文与内置脚本手册 | `const reference`、`function translateError` | 手册也是 AI 提示词的依据，修改语法时一起更新 |
| 语法、渲染 | `function compile`、`function draw` | 时间以秒计；保留复杂度限制、有限数值检查、透明输出 |
| 可视化、嵌套与模板 | `function parseTree`、`function buildVisual`、`function buildGallery` | 确认进出嵌套后修改的仍是当前层 |
| 撤销和替换 | `function replaceScript` | AI 或模板替换要能撤销；失败不能破坏原稿 |
| 动效、主题与面板 | `function animate`、`function setTheme`、`function closePanel` | 减弱动态时保留操作和焦点，不依靠动画结束才能完成主要动作 |
| 动画导出 | `function encodeGIF`、`function encodeAPNG` | 用实际导出验证格式、帧数、透明度，而非仅看进度条 |

## 改完先走这几条路

- 从模板进入两层嵌套，再回到上一级和根；分别切换脚本与可视化。
- AI 面板：真实剪贴板和手动粘贴各试一次。输入错误脚本，原稿应不变；输入正确脚本，预览后撤销应可回到原稿。
- 固定同一脚本、时间点与分辨率，比较修改前后的画布；纯工作台改版不该改变贴纸像素。
- 分别保存 PNG、GIF、APNG，并实际打开文件。预览底色不应出现在导出图里。
- 验证手机窄屏、中英文、深浅色、键盘/Esc 和系统减弱动态。桌面模拟不能替代真机操作、系统剪贴板或分享目标上的动画播放测试。

## 提交边界

不要把临时录屏、构建缓存或浏览器可执行文件加入仓库。请保留单文件末尾的第三方许可和原有 [LICENSE](../LICENSE)。提交 PR、合并和更新 Pages 是三项不同的操作；PR 中的截图应来自对应分支，不要把提案写成已上线功能。
