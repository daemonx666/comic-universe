# 共创规则 · Contributing

[中文](#zh) · [English](#en) · [返回首页 / Home](README.md)

<a id="zh"></a>
## 中文

### 从草稿到收录

1. **选一个入口。** 单篇作品可以直接提 PR。多角色联动或修改正史前，建议先开 [Issue](https://github.com/daemonx666/comic-universe/issues/new)，说明涉及哪些作品、想改什么、会影响谁。
2. **放好文件。** 从[首页目录](README.md#zh)选择位置。在对应目录新建一个小写英文短名文件夹，用连字符连接单词。例如 `comics/four-panel/last-train/README.md`，画稿依次命名为 `01.png`、`02.png`。用相对链接按阅读顺序插入图片，附对白文字或画面描述。保留目录原有的 README。
3. **写清来源。** 复制下方模板到作品页。中英文均可投稿，欢迎补译。翻译请链接原作并注明译者。填写公开笔名即可。
4. **提交 PR。** 每个 PR 聚焦一部作品或一项修改。写明改动、关联 Issue、希望归入的类别和需要审阅的地方。维护者会检查来源、可读性和设定连续性，在 PR 中记录决定。修订已收录作品时保留原署名和修改记录。

### 作品页模板

```markdown
# 作品标题

- 编剧、绘画、翻译及其他贡献者（按实际分工填写）
- 类别（正史提案 / 平行宇宙 / 同人）与语言
- 一句话简介
- 登场角色、地点、时间及相关作品链接
- 原始素材、来源链接、许可和改动说明（完全原创请注明）
- 作品许可 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## 正文或分镜

按阅读顺序列出画面、对白和图片。
```

### 正史与其他创作

- **正史提案**由维护者审阅。只有 PR 和作品页均明确标记为「正史 / Canon」才进入主时间线。涉及既有设定时，请同步更新相关档案和时间线，链接受影响的作品。
- **平行宇宙**放在 `multiverse/`，写明分歧点和所属世界。**同人作品**放在 `fanworks/`，链接灵感来源。两者默认均不改变正史。
- 欢迎讨论作品本身。指出设定冲突时附上出处，给出可以修改的具体建议。请勿骚扰他人或公开私人信息。

<a id="credit-zh"></a>
### 署名与权利

投稿人保留自己拥有的著作权。提交 PR 表示你有权按 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.zh-hans) 公开许可所提交的原创内容，并同意按此许可发布。已授出的许可对遵守条款的人不可撤销。合并或列入正史均不转让著作权，也不自动授予额外商业使用权。

请仅提交原创或有权按项目许可分享的内容。列出第三方素材的作者、链接、许可及使用范围，保留原有权利声明。不要直接使用未经授权的现有漫画角色、标志、画稿或字体文件。使用生成式工具时，注明工具、使用环节和人工修改，确认输入素材与输出内容可按本项目许可分享。

**署名示例**（将方括号内容换成真实信息）

> 《[作品名]》，[作者或笔名] 作，原作见 [作品链接]。采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)。[改编者] 翻译对白并调整分镜，改编版沿用相同许可。

保留原作提供的版权、许可、免责声明及既有修改信息。商业出版、付费改编或周边开发等超出许可的使用，请另行取得相关权利人的授权。以上投稿流程只适用于本仓库的收录，不限制许可本身允许的使用。

---

<a id="en"></a>
## English

### From draft to publication

1. **Pick a starting point.** For a standalone work, open a PR directly. For a crossover or a change to canon, consider [opening an issue](https://github.com/daemonx666/comic-universe/issues/new) first. List the works involved, the proposed change and who it affects.
2. **Organize the files.** Choose a [directory](README.md#en) and create a folder with a short lowercase English name separated by hyphens, such as `comics/four-panel/last-train/README.md`. Number images `01.png`, `02.png` and so on. Embed them in reading order with relative links and include dialogue or panel descriptions. Keep the parent directory’s README intact.
3. **Document the sources.** Copy the template below into the work’s page. Submissions in Chinese or English are welcome, as are translations. Link to the original and credit the translator. A public pen name is enough.
4. **Open a PR.** Focus on one work or change. Describe the changes, related issues, proposed category and points for review. Maintainers check provenance, readability and continuity and record their decision in the PR. Preserve previous credits and change notes when revising a work.

### Work page template

```markdown
# Title

- Credits for writing, art, translation and other roles as applicable
- Category (canon proposal / multiverse / fan work) and language
- One-sentence pitch
- Characters, location, time and links to related works
- Source materials, links, licenses and changes (state if entirely original)
- License [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Story or storyboard

List panel descriptions, dialogue and images in reading order.
```

### Canon and other works

- **Canon proposals** enter the main timeline only when maintainers mark both the PR and the work’s page as “正史 / Canon”. Update affected records and timeline entries and link to the relevant works.
- **Parallel worlds** belong in `multiverse/`. Name the world and the point of divergence. **Fan works** belong in `fanworks/`. Link to the inspiration. Neither changes canon by default.
- Discuss the work respectfully. Cite continuity conflicts and suggest specific edits. Do not harass others or disclose private information.

<a id="credit-en"></a>
### Attribution and rights

Contributors retain their copyright. By submitting a PR, you confirm that you have the right to license your original contributions under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.en) and agree to publish them under those terms. The license cannot be revoked for people who follow its terms. Neither merging nor canon status transfers copyright or grants additional commercial rights.

Submit only original material or content you have the right to share under the project’s terms. Identify third-party creators, links, licenses and scope of use. Preserve existing notices. Avoid unauthorized use of existing comic characters, logos, artwork or font files. If you use generative tools, identify the tools, the steps they assisted with and your own edits. Check that you can share the inputs used in the work and the resulting material under the project’s terms.

**Attribution example** (replace the bracketed text)

> “[Title]” by [creator or pen name], available at [original link], licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). [Adapter] translated the dialogue and revised the panel layout. This adaptation uses the same license.

Retain supplied copyright, license and disclaimer notices and records of earlier changes. For uses beyond the license, such as commercial publishing, paid adaptations or merchandise, obtain separate permission from the relevant rights holders. The submission process governs inclusion in this repository only. It does not limit uses allowed by the license.

[LICENSE](LICENSE) · [Home](README.md#en)
