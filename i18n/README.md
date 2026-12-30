# i18n 工作说明

目标语言：`ru`（俄语）、`zh-Hans`（简体中文）、`tr`（土耳其语）、`ar`（阿拉伯语，RTL）。

文章内容全部是纯 `.md`，路径按 Docusaurus 3 的原生 i18n 结构摆放：

```
i18n/<locale>/docusaurus-plugin-content-docs/current/<docs 中的相对路径>.md
```

例如英文源文件在 `docs/mental-health/stay-alive.md`，俄语译文就放在
`i18n/ru/docusaurus-plugin-content-docs/current/mental-health/stay-alive.md`。

## 优先级

### 第一批（已完成，四种语言）

1. `Stay Alive Full Wiki Edition.md`
   - 目标路径：`mental-health/stay-alive.md`
   - 理由：危机/自伤干预，读者最需要先读懂；篇幅短，适合作为翻译质量样板。
   - 状态：ru / zh-Hans / tr / ar 均已翻译并对照英文源文件校验（标题层级、链接、数字、危机电话、安全提示）。

### 第二批（大部分已完成，四种语言）

1. `HRT 进阶指南：血检、注射、变化时间线与抗雄药物.md` → `hrt/advanced-hrt-guide.md`
   - 状态：ru / zh-Hans / tr / ar 已完成并校验。
2. 线上已有的 `HRT Medication Guide`（本地目前没有源文件，`hrt/medication-guide.md`）
   - 状态：**待补**。需要先同步英文源文件到本地 `docs/` 后再翻译。
3. `Mood, Mental Health and HRT A Practical Guide.md` → `mental-health/mood-mental-health-and-hrt.md`
   - 状态：ru / zh-Hans / tr / ar 已完成并校验。
4. `Transmasculine Health and Transition Wiki.md` → `hrt/transmasculine-health-and-transition.md`
   - 状态：ru / zh-Hans / tr / ar 已完成并校验。

### 第三批（进行中，四种语言）

1. 四篇术后/手术不理想指南（`surgery/` 下四个页面）
   - `Article 1 - After Surgery A Trans Woman's Guide.md` → `surgery/after-surgery-trans-women.md`（进行中）
   - `Article 2 - After Surgery A Trans Man's Guide.md` → `surgery/after-surgery-trans-men.md`（进行中）
   - `When Surgery Doesn't Go as Planned A Guide for Trans Women (FFS and SRS).md` → `surgery/surgery-when-it-doesnt-go-as-planned-trans-women.md`（进行中）
   - `When Surgery Doesn't Go as Planned A Guide for Trans Men and Transmasculine Peop.md` → `surgery/surgery-when-it-doesnt-go-as-planned-trans-men.md`（进行中）
2. `OpSec for Targets...md` → `privacy-security/opsec-for-targets.md`（进行中）
3. 其余 12 篇身份系列、Tor/I2P/AES/加密货币指南（可按需往后排）

### 新增内容检查记录（2026-12-24）

- 本地 `wiki/` 目录暂无比 `Stay Alive Full Wiki Edition.md`（2026-12-24 01:07）更新的 `.md` 文件。
- 线上站点 sitemap 相比上次抓取只新增了 `/docs/mental-health/stay-alive/`，对应第一批已完成翻译的 `Stay Alive`。
- 本地未翻译文章中优先级最高的是第三批：四篇手术指南 + `OpSec for Targets`。

## 翻译约定

- 译文保持 Markdown 结构一致：标题层级、列表、表格、强调、复选框、链接地址全部不变。
- 不增删安全提示和法律/医疗限定语；电话号码、数字、组织名保持可查。
- 不添加 frontmatter；与当前英文源文件一样直接从一级标题开始。
- 阿拉伯语使用 `ar` locale，并在 Docusaurus 配置中设 `direction: 'rtl'`。
- 中文使用 `zh-Hans` locale；可在配置中把路径设成 `/zh/`。
- 新文章或改稿后，如果英文内容变了，对应译文需要同步更新再发布。

## Docusaurus 配置参考

`docusaurus.config.js` 中加入：

```js
i18n: {
  defaultLocale: 'en',
  locales: ['en', 'ru', 'zh-Hans', 'tr', 'ar'],
  localeConfigs: {
    en: { label: 'English', direction: 'ltr', htmlLang: 'en' },
    ru: { label: 'Русский', direction: 'ltr', htmlLang: 'ru' },
    'zh-Hans': { label: '简体中文', direction: 'ltr', htmlLang: 'zh-Hans', path: 'zh' },
    tr: { label: 'Türkçe', direction: 'ltr', htmlLang: 'tr' },
    ar: { label: 'العربية', direction: 'rtl', htmlLang: 'ar' },
  },
},
```

导航栏加语言切换：

```js
themeConfig: {
  navbar: {
    items: [
      // ...现有导航项
      { type: 'localeDropdown', position: 'right' },
    ],
  },
},
```

界面文案（导航、页脚、搜索框等）需要用官方命令生成后再翻译：

```bash
npm run write-translations -- --locale ru
npm run write-translations -- --locale zh-Hans
npm run write-translations -- --locale tr
npm run write-translations -- --locale ar
```

生成的文件在 `i18n/<locale>/` 下（`navbar.json`、`footer.json`、`current.json` 等）。
`docusaurus-plugin-content-docs/current.json` 用于侧边栏分类标签的翻译，也需要单独改。

## 上线前检查

- 复制整个 `i18n/` 目录到 Docusaurus 项目根目录，与现有 `i18n/` 合并（不要覆盖已有文件）。
- 英文版需要先有 `docs/mental-health/stay-alive.md`，否则译文没有对应的文档 ID。
- 构建：`npm run build`；本地预览：`npm run start -- --locale ar`。
- 检查阿拉伯语页面的 `dir="rtl"`、代码块方向，以及语言切换链接是否正确。
- 搜索是多语言独立的：`@easyops-cn/docusaurus-search-local` 每个 locale 会各自生成索引；9MB 的单语索引会放大，建议同时开启 gzip/brotli。
