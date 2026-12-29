# xhs-note-creator

中文 · [English](README.en.md)

把一份 Markdown 排成小红书封面和一组正文卡片。想比较手绘风和复古风，换一下 `-t` 参数，分别导出就能对照。做图不需要登录小红书。

[看主题示例](README.reference.md) · [打开示例文稿](assets/example.md) · [让助手帮忙写文案](SKILL.md)

## 先出一组图

在仓库根目录任选一种方式。两条命令用的是同一份稿子，结果分别放在不同目录，方便比较。

**Python** 适合正文长短不一、希望按渲染高度自动分页的笔记。

```bash
python -m pip install markdown PyYAML playwright
python -m playwright install chromium
python scripts/render_xhs.py assets/example.md -t sketch -m auto-split -o out/sketch
```

**Node.js** 适合已经用 `---` 分好页的稿子。

```bash
npm install
npx playwright install chromium
node scripts/render_xhs.js assets/example.md -t retro -m separator -o out/retro
```

打开输出目录里的 `cover.png` 和 `card_1.png` 看看。要单独比较配色，用同一个脚本和分页模式再跑一遍，只换主题和输出目录。

## 换成自己的笔记

把文件开头的 `title` 和 `subtitle` 换成封面文案。正文里的 `---` 在 `separator` 模式下换页，适合把问题和答案放在两张卡上。

```markdown
---
title: "我读论文时先看哪一页"
subtitle: "一次组会前的准备"
---

# 先猜一下

这篇论文最重要的结论是哪一句？

---

# 再翻到主表

哪一行实验最能支持它？
```

需要固定尺寸时可以试 `auto-fit`，允许卡片高低不一时试 `dynamic`。八套主题的说明见 [STYLES.md](STYLES.md)，配色和字体可以直接在 [主题 CSS](assets/themes) 里改。

## 发布是可选的

可以直接带着 PNG 去手动发布。要用 [Python 发布脚本](scripts/publish_xhs.py)，先安装[完整依赖](requirements.txt)，参考 [env.example.txt](env.example.txt) 在本机配置 `XHS_COOKIE`。别把 Cookie 或 `.env` 提交到 Git。

即使是下面的检查命令，脚本也会先读取 Cookie。示例取自上面的 Python 输出目录。保留 `--dry-run` 只检查这两张图，去掉它会尝试实际发布，默认为私密。平台接口和登录状态会影响结果。

```bash
python -m pip install -r requirements.txt
python scripts/publish_xhs.py --dry-run --title "排版预览" --images out/sketch/cover.png out/sketch/card_1.png
```

已有长文并且需要在段落间插图，可以看 [xhs-longform-private-publisher](https://github.com/cnfjlhj/xhs-longform-private-publisher)。

本仓从 [ai-collab-playbook](https://github.com/cnfjlhj/ai-collab-playbook) 整理而来。上游项目为 [comeonzhj/Auto-Redbook-Skills](https://github.com/comeonzhj/Auto-Redbook-Skills)，[参考文档](README.reference.md) 保留了上游效果图、致谢和许可信息。
