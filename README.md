# today-papermorph

```yaml
skill: papermorph
repo: https://github.com/AlibabaDamo888/today-papermorph
for: Today (todayai.cn) local skill
category: visual
what: "把故事/书稿做成可运行的静态 HTML 交互书：纸偶风格的画面、翻页/滚动叙事、地图式时间线、旁白脚本。"
use_when:
  - "要规划一本交互式网页绘本/动画书"
  - "要个可运行 HTML 的书稿分镜"
  - "要做滚动的历史/地图叙事"
not_for:
  - "剪辑现成视频"
  - "生成配音或图片（上游需联网模型）"
triggers:
  - "做成电子书"
  - "绘本动画"
  - "纸偶书"
  - "交互式纪录片"
  - "滚动叙事页"
  - "papermorph"
skill_path: ~/.today/skills/user/papermorph/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-papermorph.git ~/.today/skills/user/papermorph
commands:
  - "读 references/ 的分镜与书本结构规范，手写单文件 HTML"
input: "一个故事、书稿或主题"
output: "书稿结构（章/页/镜头）+ 可运行的静态 HTML 书页文件"
runtime: "纯提示词（上游脚本层未随仓）"
upstream: https://github.com/DozenTwelve/Papermorph
upstream_stars: "3,518"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [DozenTwelve/Papermorph](https://github.com/DozenTwelve/Papermorph)（2026-12-28：3,518 ★ · MIT）。

上游 `scripts/` 会下载它自己的引擎包、调用在线生图与语音（ElevenLabs），并把大片素材渲染成视频，本仓库**没有搬 `scripts/` 与 `assets/`**，只保留 `SKILL.md` 与 `references/`，按规范手写静态 HTML。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-papermorph.git ~/.today/skills/user/papermorph
```

装好后说「把这个童话做成 5 页纸偶绘本」，会先给分镜表，再写 HTML。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词 + references。上游 scripts（引擎下载/在线生图/语音）未搬，已注明。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/
```

## 致谢

- 上游：[DozenTwelve/Papermorph](https://github.com/DozenTwelve/Papermorph)

## 许可证

MIT，见 `LICENSE`。
