---
name: Library/Butea/Board
description: Butea Wiki waterfall masonry knowledge board widget (butea.board) with airy layout, concise card covers, live search, filters, and inline preview.
---
Butea Wiki 卡片瀑布流知识看板组件：宽幅舒展画布、最短列优先瀑布流、极简封面索引、实时检索与页内安全速览。

```space-style
/* priority: 25 */

/* 仅对标记为 #butea-board 的看板页放宽画布，不影响常规笔记 740px 阅读宽度 */
body.butea-board-page #sb-main,
body.butea-board-page #sb-main .cm-editor {
  --editor-width: 1360px;
}

body.butea-board-page #sb-main .cm-editor .cm-content {
  max-width: min(1360px, 100%) !important;
  width: 100%;
  box-sizing: border-box;
  padding-left: 24px;
  padding-right: 24px;
}

body.butea-board-page #sb-main .cm-editor .cm-line {
  padding-left: 0;
  padding-right: 0;
}

body.butea-board-page #sb-main .cm-editor .sb-frontmatter {
  background: transparent;
  border: none;
  padding: 0;
  margin: 0;
}

.butea-board-fm-stub {
  font-family: var(--ui-font);
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 11px;
  color: var(--subtle-color);
  opacity: 0.42;
  padding: 2px 0;
  transition: opacity 0.16s ease;
}

.butea-board-fm-stub:hover {
  opacity: 0.85;
}

/* 看板根容器：显式指定 UI 字体，防止继承代码块等宽字体 */
.butea-board {
  font-family: var(--ui-font);
  color: var(--root-color);
  line-height: 1.55;
  padding: 2px 0 36px;
  box-sizing: border-box;
  width: 100%;
}

.butea-board *,
.butea-board *::before,
.butea-board *::after {
  box-sizing: border-box;
}

/* 去盒化清爽页头 */
.butea-board__header {
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding: 4px 0 18px;
  border-bottom: 1px solid var(--ui-surface-border-color);
  margin-bottom: 24px;
}

.butea-board__top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
}

.butea-board__brand {
  display: flex;
  align-items: center;
  gap: 11px;
  min-width: 0;
}

.butea-board__avatar {
  width: 32px;
  height: 32px;
  border-radius: 9px;
  background: #F3F0EA;
  border: 1px solid var(--ui-surface-border-color);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  overflow: hidden;
}

.butea-board__avatar img {
  width: 26px;
  height: 26px;
  image-rendering: pixelated;
  display: block;
}

.butea-board__title-row {
  display: flex;
  align-items: baseline;
  gap: 10px;
  flex-wrap: wrap;
}

.butea-board__title {
  font-size: 20px;
  font-weight: 700;
  letter-spacing: -0.015em;
  color: var(--root-color);
  margin: 0;
}

.butea-board__count {
  font-size: 12.5px;
  font-weight: 500;
  color: var(--subtle-color);
  font-variant-numeric: tabular-nums;
}

/* 右侧极简工具控件 */
.butea-board__controls {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.butea-board__search-wrap {
  position: relative;
  display: inline-flex;
  align-items: center;
}

.butea-board__search {
  width: 200px;
  max-width: 100%;
  height: 32px;
  padding: 0 28px 0 12px;
  border-radius: 9999px;
  border: 1px solid var(--ui-surface-border-color);
  background: var(--root-background-color);
  color: var(--root-color);
  font-family: var(--ui-font);
  font-size: 12.5px;
  outline: none;
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}

.butea-board__search:focus {
  border-color: var(--ui-accent-color);
  box-shadow: 0 0 0 2px var(--tone-accent-soft);
}

.butea-board__search::placeholder {
  color: var(--subtle-color);
  opacity: 0.72;
}

.butea-board__search-clear {
  position: absolute;
  right: 7px;
  width: 18px;
  height: 18px;
  border: none;
  background: transparent;
  color: var(--subtle-color);
  font-size: 14px;
  line-height: 1;
  cursor: pointer;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0;
}

.butea-board__search-clear:hover {
  background: var(--subtle-background-color);
  color: var(--root-color);
}

.butea-board__seg {
  display: inline-flex;
  align-items: center;
  padding: 2px;
  border-radius: 9px;
  background: var(--tone-neutral-soft);
  border: 1px solid var(--ui-surface-border-color);
  gap: 2px;
}

.butea-board__seg-btn {
  height: 26px;
  padding: 0 10px;
  border: none;
  border-radius: 7px;
  background: transparent;
  color: var(--subtle-color);
  font-family: var(--ui-font);
  font-size: 12px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.14s ease, color 0.14s ease;
  white-space: nowrap;
}

.butea-board__seg-btn:hover {
  color: var(--root-color);
}

.butea-board__seg-btn.is-active {
  background: var(--root-background-color);
  color: var(--root-color);
  font-weight: 600;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.06);
}

.butea-board__toggle-btn {
  height: 30px;
  padding: 0 10px;
  border-radius: 9px;
  border: 1px solid transparent;
  background: transparent;
  color: var(--subtle-color);
  font-family: var(--ui-font);
  font-size: 12px;
  font-weight: 500;
  cursor: pointer;
  transition: border-color 0.14s ease, color 0.14s ease, background-color 0.14s ease;
  white-space: nowrap;
}

.butea-board__toggle-btn:hover {
  color: var(--root-color);
  background: var(--subtle-background-color);
}

.butea-board__toggle-btn.is-active {
  background: var(--tone-accent-soft);
  border-color: color-mix(in srgb, var(--ui-accent-color) 40%, transparent);
  color: var(--ui-accent-strong-color);
  font-weight: 600;
}

/* 分类筛选胶囊条 */
.butea-board__filters {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.butea-board__pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 28px;
  padding: 0 11px;
  border-radius: 9999px;
  border: 1px solid transparent;
  background: var(--tone-neutral-soft);
  color: var(--subtle-color);
  font-family: var(--ui-font);
  font-size: 12.5px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.14s ease;
}

.butea-board__pill:hover {
  color: var(--root-color);
  border-color: var(--ui-surface-border-color);
}

.butea-board__pill.is-active {
  background: var(--root-color);
  border-color: var(--root-color);
  color: var(--root-background-color);
  font-weight: 600;
}

.butea-board__pill-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  flex-shrink: 0;
}

.butea-board__pill-count {
  font-size: 11px;
  opacity: 0.68;
  font-variant-numeric: tabular-nums;
}

.butea-board__active-tag {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  height: 28px;
  padding: 0 11px;
  border-radius: 9999px;
  border: 1px solid color-mix(in srgb, var(--ui-accent-color) 45%, transparent);
  background: var(--tone-accent-soft);
  color: var(--ui-accent-strong-color);
  font-family: var(--ui-font);
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
}

/* 瀑布流多列容器：加大栏距形成呼吸感 */
.butea-board__masonry {
  display: flex;
  align-items: flex-start;
  gap: 22px;
  width: 100%;
}

.butea-board__col {
  flex: 1 1 0;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 22px;
}

/* 单张笔记卡片 */
.butea-card {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 20px 22px 16px;
  border-radius: 16px;
  background: #FFFFFF;
  border: 1px solid color-mix(in srgb, var(--ui-surface-border-color) 85%, transparent);
  box-shadow: 0 1px 3px rgba(32, 36, 38, 0.03), 0 6px 18px rgba(32, 36, 38, 0.025);
  transition: transform 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
  cursor: pointer;
}

html[data-sb-scheme="dark"] .butea-card {
  background: var(--tone-neutral-soft);
  border-color: var(--ui-surface-border-color);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.22);
}

.butea-card:hover {
  transform: translateY(-2px);
  border-color: color-mix(in srgb, var(--ui-accent-color) 45%, var(--ui-surface-border-color));
  box-shadow: 0 8px 24px rgba(32, 36, 38, 0.075);
}

html[data-sb-scheme="dark"] .butea-card:hover {
  box-shadow: 0 10px 26px rgba(0, 0, 0, 0.36);
}

.butea-card.is-archived {
  opacity: 0.68;
}

.butea-card.is-archived:hover {
  opacity: 0.96;
}

.butea-tone-project { --card-tone: var(--tone-accent); --card-tone-soft: var(--tone-accent-soft); }
.butea-tone-system { --card-tone: var(--tone-success); --card-tone-soft: var(--tone-success-soft); }
.butea-tone-playbook { --card-tone: var(--tone-warning); --card-tone-soft: var(--tone-warning-soft); }
.butea-tone-knowledge { --card-tone: var(--tone-info); --card-tone-soft: var(--tone-info-soft); }
.butea-tone-inbox { --card-tone: var(--tone-danger); --card-tone-soft: var(--tone-danger-soft); }
.butea-tone-log { --card-tone: var(--tone-neutral); --card-tone-soft: var(--tone-neutral-soft); }

/* 卡片顶行：类型 + 领域 + 日期 */
.butea-card__meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
}

.butea-card__meta-left {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
  min-width: 0;
}

.butea-card__type-badge {
  display: inline-flex;
  align-items: center;
  padding: 2px 9px;
  border-radius: 9999px;
  font-size: 11px;
  font-weight: 600;
  background: var(--card-tone-soft);
  color: var(--card-tone);
  letter-spacing: 0.01em;
}

.butea-card__domain {
  font-size: 11px;
  color: var(--subtle-color);
  cursor: pointer;
  padding: 1px 6px;
  border-radius: 5px;
  transition: background-color 0.14s ease, color 0.14s ease;
}

.butea-card__domain:hover {
  background: var(--subtle-background-color);
  color: var(--root-color);
}

.butea-card__meta-right {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  flex-shrink: 0;
}

.butea-card__archived-pill {
  font-size: 10.5px;
  padding: 1px 6px;
  border-radius: 5px;
  background: var(--subtle-background-color);
  color: var(--subtle-color);
}

.butea-card__date {
  font-size: 11.5px;
  color: var(--subtle-color);
  font-variant-numeric: tabular-nums;
  opacity: 0.85;
}

/* 标题与可选路径 */
.butea-card__head {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.butea-card__title {
  font-size: 16px;
  font-weight: 700;
  line-height: 1.42;
  color: var(--root-color);
  margin: 0;
  word-break: break-word;
  transition: color 0.14s ease;
}

.butea-card:hover .butea-card__title {
  color: var(--ui-accent-strong-color);
}

.butea-card__path {
  font-size: 11px;
  color: var(--subtle-color);
  opacity: 0.72;
  font-family: var(--editor-monospace-font);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* 正文内容预览区 */
.butea-card__body {
  display: flex;
  flex-direction: column;
  gap: 10px;
  font-family: var(--editor-font);
  font-size: 13.5px;
  line-height: 1.7;
  color: color-mix(in srgb, var(--root-color) 76%, var(--subtle-color));
}

.butea-card__lead,
.butea-card__quote {
  margin: 0;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
  word-break: break-word;
}

.butea-card__quote {
  padding: 6px 11px;
  border-left: 2.5px solid var(--card-tone, var(--ui-accent-color));
  background: var(--tone-neutral-soft);
  border-radius: 0 8px 8px 0;
  font-size: 13px;
  line-height: 1.65;
  color: color-mix(in srgb, var(--root-color) 84%, var(--subtle-color));
}

html[data-sb-scheme="dark"] .butea-card__quote {
  background: rgba(255, 255, 255, 0.04);
}

/* 纯 div 要点列表：彻底规避 SilverBullet .cm-editor 对 ul/li 注入额外圆点 */
.butea-card__list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.butea-card__row {
  display: flex;
  align-items: flex-start;
  gap: 7px;
  font-size: 13px;
  line-height: 1.55;
  word-break: break-word;
}

.butea-card__bullet {
  color: var(--card-tone, var(--subtle-color));
  opacity: 0.78;
  font-weight: 700;
  flex-shrink: 0;
  line-height: 1.55;
  font-size: 12px;
}

.butea-card__row.is-done {
  color: var(--subtle-color);
  text-decoration: line-through;
  text-decoration-color: color-mix(in srgb, var(--subtle-color) 55%, transparent);
}

.butea-card__subhead {
  font-family: var(--ui-font);
  font-size: 11px;
  font-weight: 600;
  color: var(--subtle-color);
  opacity: 0.85;
  letter-spacing: 0.02em;
}

/* 详细模式章节大纲芯片 */
.butea-card__sections {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin-top: 2px;
}

.butea-card__section-chip {
  font-family: var(--ui-font);
  font-size: 11px;
  color: var(--subtle-color);
  background: var(--subtle-background-color);
  padding: 2px 8px;
  border-radius: 6px;
  max-width: 100%;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* 展开全文速览区 */
.butea-card__expanded {
  margin-top: 2px;
  padding: 12px 14px;
  border-radius: 11px;
  background: var(--root-background-color);
  border: 1px solid var(--ui-surface-border-color);
  max-height: 360px;
  overflow-y: auto;
  font-family: var(--editor-font);
  font-size: 13px;
  line-height: 1.65;
  color: var(--root-color);
  cursor: auto;
}

.butea-card__expanded h1,
.butea-card__expanded h2,
.butea-card__expanded h3 {
  font-size: 13.5px;
  margin: 10px 0 4px;
  color: var(--root-color);
}

.butea-card__expanded h1:first-child,
.butea-card__expanded h2:first-child,
.butea-card__expanded h3:first-child {
  margin-top: 0;
}

.butea-card__expanded p {
  margin: 4px 0;
}

.butea-card__expanded ul,
.butea-card__expanded ol {
  margin: 4px 0;
  padding-left: 18px;
}

.butea-card__expanded pre {
  padding: 8px 10px;
  border-radius: 8px;
  background: var(--tone-neutral-soft);
  overflow-x: auto;
  font-size: 11.5px;
  font-family: var(--editor-monospace-font);
}

.butea-card__expanded code {
  font-family: var(--editor-monospace-font);
  font-size: 0.9em;
}

.butea-card__expanded table {
  width: 100%;
  border-collapse: collapse;
  font-size: 11.5px;
  margin: 6px 0;
}

.butea-card__expanded th,
.butea-card__expanded td {
  border: 1px solid var(--ui-surface-border-color);
  padding: 4px 6px;
  text-align: left;
}

.butea-card__expanded-foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin-top: 10px;
  padding-top: 8px;
  border-top: 1px dashed var(--ui-surface-border-color);
  font-family: var(--ui-font);
  font-size: 11.5px;
  color: var(--subtle-color);
}

.butea-card__open-link {
  border: none;
  background: transparent;
  padding: 2px 4px;
  color: var(--ui-accent-strong-color);
  font-family: var(--ui-font);
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
}

.butea-card__open-link:hover {
  text-decoration: underline;
}

/* 卡片底部：轻量标签 + 极轻速览文字按钮 */
.butea-card__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding-top: 10px;
  margin-top: auto;
  border-top: 1px solid color-mix(in srgb, var(--ui-surface-border-color) 52%, transparent);
  flex-wrap: wrap;
}

.butea-card__tags {
  display: flex;
  align-items: center;
  gap: 5px;
  flex-wrap: wrap;
  min-width: 0;
}

.butea-card__tag {
  border: none;
  background: var(--subtle-background-color);
  color: var(--subtle-color);
  font-family: var(--ui-font);
  font-size: 11px;
  padding: 2px 7px;
  border-radius: 9999px;
  cursor: pointer;
  transition: background-color 0.14s ease, color 0.14s ease;
}

.butea-card__tag:hover,
.butea-card__tag.is-active {
  background: var(--tone-accent-soft);
  color: var(--ui-accent-strong-color);
}

.butea-card__actions {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin-left: auto;
  flex-shrink: 0;
}

.butea-card__stat {
  font-size: 11px;
  color: var(--subtle-color);
  opacity: 0.78;
  font-variant-numeric: tabular-nums;
}

.butea-card__text-btn {
  border: none;
  background: transparent;
  color: var(--subtle-color);
  font-family: var(--ui-font);
  font-size: 12px;
  font-weight: 500;
  padding: 2px 4px;
  border-radius: 6px;
  cursor: pointer;
  transition: color 0.14s ease, background-color 0.14s ease;
}

.butea-card__text-btn:hover {
  color: var(--ui-accent-strong-color);
  background: var(--tone-accent-soft);
}

/* 空状态 */
.butea-board__empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 56px 20px;
  border-radius: 16px;
  border: 1px dashed var(--ui-surface-border-color);
  background: var(--tone-neutral-soft);
  color: var(--subtle-color);
  text-align: center;
}

.butea-board__empty-btn {
  padding: 6px 14px;
  border-radius: 9999px;
  border: 1px solid var(--ui-accent-color);
  background: var(--tone-accent-soft);
  color: var(--ui-accent-strong-color);
  font-family: var(--ui-font);
  font-size: 12.5px;
  font-weight: 600;
  cursor: pointer;
}

@media (max-width: 680px) {
  body.butea-board-page #sb-main .cm-editor .cm-content {
    padding-left: 14px;
    padding-right: 14px;
  }
  .butea-board__header {
    padding: 2px 0 14px;
    margin-bottom: 18px;
  }
  .butea-board__search {
    width: 100%;
  }
  .butea-board__search-wrap {
    flex: 1 1 180px;
  }
  .butea-card {
    padding: 16px 16px 13px;
  }
}
```

```space-lua
-- priority: 20
butea = butea or {}
butea._boardCache = butea._boardCache or {}
butea._boardState = butea._boardState or {
  typeFilter = "all",
  tagFilter = nil,
  search = "",
  sort = "updated",
  density = "clean",
  onlyActive = false,
  expanded = {},
}

local OOP_PIXEL_URI = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyOCAyOCIgd2lkdGg9IjI0MCIgaGVpZ2h0PSIyNDAiIHJvbGU9ImltZyIgYXJpYS1sYWJlbD0ib09wcyBGYXZpY29uIChXYXJtIFBhcGVyIFRpbGUpIj4KICA8dGl0bGU+b09wcyBGYXZpY29uIChXYXJtIFBhcGVyIFRpbGUpPC90aXRsZT4KICA8cmVjdCB3aWR0aD0iMjgiIGhlaWdodD0iMjgiIHJ4PSI2IiBmaWxsPSIjRjNGMEVBIi8+CiAgPHBhdGggZmlsbD0iI0ZGNUEwNSIgZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNNyA0SDhWNUg5VjNIMTFWNEgxMlY1SDEzVjNIMTVWNUgxNlY3SDE3VjZIMTlWN0gxOFY4SDlWN0g4VjZIN1oiLz4KICA8cGF0aCBmaWxsPSIjNUM3NTQ0IiBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0xNyA0SDE4VjNIMjBWNUgxOVY2SDE4VjVIMTdaTTIxIDVIMjJWNEgyNFY2SDIzVjdIMjFaIi8+CiAgPHBhdGggZmlsbD0iIzIwMjQyNiIgZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNNiAxNkg3VjExSDhWMTBIOVY5SDExVjhIMTNWOUgxOVYxMEgyMFYxMUgyMVYxNkgyMlYxOUgyMVYyMEgyMFYxOEgxOVYyMEgyMFYyMkgxOVYyNEgxNlYyM0gxNVYyMkgxM1YyM0gxMlYyNEg5VjIySDhWMjBIOVYxOEg4VjIwSDdWMTlINlpNMTAgMTJWMTRIMTJWMTJaTTE2IDEyVjE1SDE4VjEyWiIvPgo8L3N2Zz4K"

tag.define {
  name = "butea-board",
  icon = "layout-grid",
  pageDecoration = {
    cssClasses = { "butea-board-page" },
  },
  renderFrontmatter = function()
    return widget.htmlBlock(dom.div {
      class = "butea-board-fm-stub",
      dom.text("Butea Board · 点击此处可编辑页面元信息"),
    })
  end,
}

local TYPE_META = {
  all       = { label = "全部",   order = 0, tone = "var(--root-color)",   cls = "butea-tone-log" },
  inbox     = { label = "收件箱", order = 1, tone = "var(--tone-danger)",  cls = "butea-tone-inbox" },
  project   = { label = "项目",   order = 2, tone = "var(--tone-accent)",  cls = "butea-tone-project" },
  system    = { label = "系统",   order = 3, tone = "var(--tone-success)", cls = "butea-tone-system" },
  playbook  = { label = "速查卡", order = 4, tone = "var(--tone-warning)", cls = "butea-tone-playbook" },
  knowledge = { label = "知识",   order = 5, tone = "var(--tone-info)",    cls = "butea-tone-knowledge" },
  log       = { label = "日志",   order = 6, tone = "var(--tone-neutral)", cls = "butea-tone-log" },
}

local TYPE_ORDER = { "all", "inbox", "project", "system", "playbook", "knowledge", "log" }

-- UTF-8 安全截断，避免中文多字节字符被腰斩
local function utf8Truncate(str, maxChars)
  if type(str) ~= "string" then return "" end
  local len = #str
  if len <= maxChars then return str end
  local chars = 0
  local i = 1
  while i <= len do
    local b = string.byte(str, i)
    if b < 128 or b >= 192 then
      chars = chars + 1
      if chars > maxChars then
        return string.sub(str, 1, i - 1) .. "…"
      end
    end
    i = i + 1
  end
  return str
end

local function trim(s)
  if type(s) ~= "string" then return "" end
  return (s:gsub("^%s+", ""):gsub("%s+$", ""))
end

-- 清理行内 Markdown 语法噪音，保留人眼舒适的纯文本摘要
local function cleanInlineMarkdown(s)
  if type(s) ~= "string" then return "" end
  s = s:gsub("%[%[([^|%]]+)|([^%]]+)%]%]", "%2")
  s = s:gsub("%[%[([^%]]+)%]%]", "%1")
  s = s:gsub("%[([^%]]+)%]%(([^%)]+)%)", "%1")
  s = s:gsub("`([^`]+)`", "%1")
  s = s:gsub("%*%*([^%*]+)%*%*", "%1")
  s = s:gsub("__([^_]+)__", "%1")
  s = s:gsub("%*([^%*]+)%*", "%1")
  s = s:gsub("~~([^~]+)~~", "%1")
  s = s:gsub("%s+", " ")
  return trim(s)
end

local function isNoiseLine(cleaned)
  if cleaned == "" then return true end
  if string.startsWith(cleaned, "关联：") or string.startsWith(cleaned, "关联:") then return true end
  if string.startsWith(cleaned, "相关页面") then return true end
  if cleaned:match("^https?://%S+$") then return true end
  return false
end

local function basename(path)
  return (tostring(path):match("([^/]+)$") or tostring(path))
end

local function inferType(p)
  if type(p.type) == "string" and TYPE_META[p.type] then
    return p.type
  end
  local n = p.name or ""
  if string.startsWith(n, "00-inbox/") then return "inbox" end
  if string.startsWith(n, "10-projects/") then return "project" end
  if string.startsWith(n, "20-systems/") then return "system" end
  if string.startsWith(n, "25-playbooks/") then return "playbook" end
  if string.startsWith(n, "30-knowledge/") then return "knowledge" end
  if string.startsWith(n, "40-log/") then return "log" end
  return "knowledge"
end

local function isBoardNote(p)
  if not p or type(p.name) ~= "string" then return false end
  local n = p.name
  if n == "index" or n == "board" or n == "AGENTS" then return false end
  if string.startsWith(n, "Library/") then return false end
  if string.startsWith(n, "_templates/") then return false end
  if string.find(n, "/README$") then return false end
  return true
end

local function stripFrontmatter(text)
  if type(text) ~= "string" then return "" end
  local normalized = text:gsub("\r\n", "\n")
  if string.startsWith(normalized, "---\n") then
    local _, endIdx = string.find(normalized, "\n%-%-%-[ \t]*\n", 4)
    if endIdx then
      return string.sub(normalized, endIdx + 1)
    end
  end
  return normalized
end

local function parseNoteContent(p)
  local cacheKey = p.name
  local stamp = "v2:" .. tostring(p.lastModified or "") .. ":" .. tostring(p.size or "") .. ":" .. tostring(p.summary or "")
  local cached = butea._boardCache[cacheKey]
  if cached and cached.stamp == stamp then
    return cached
  end

  local ok, raw = pcall(space.readPage, p.name)
  if not ok or type(raw) ~= "string" then
    raw = ""
  end

  local noteType = inferType(p)
  local isChronological = (noteType == "inbox" or noteType == "log")
  local body = stripFrontmatter(raw)

  local title = nil
  local quote = nil
  local lead = nil
  local allBullets = {}
  local items = {}
  local sections = {}
  local searchParts = {}

  local lineCount = 0
  local tasksDone = 0
  local tasksTotal = 0
  local hasMermaid = false

  local inFence = false
  local skipSection = false
  local currentHeading = nil
  local FENCE = string.rep("`", 3)

  for line in (body .. "\n"):gmatch("([^\n]*)\n") do
    lineCount = lineCount + 1
    local t = trim(line)

    if string.startsWith(t, FENCE) then
      if not inFence then
        inFence = true
        local lang = string.lower(trim(string.sub(t, 4)))
        if lang == "mermaid" then
          hasMermaid = true
        end
      else
        inFence = false
      end
    elseif not inFence then
      local h1 = t:match("^#%s+(.+)$")
      local h2 = t:match("^##%s+(.+)$")
      local h3 = t:match("^###%s+(.+)$")

      if h1 then
        if not title then
          title = cleanInlineMarkdown(h1)
        end
        skipSection = false
      elseif h2 then
        local cleanH2 = cleanInlineMarkdown(h2)
        if string.find(cleanH2, "关联页面") or string.find(cleanH2, "变更记录") then
          skipSection = true
        else
          skipSection = false
          currentHeading = cleanH2
          if #sections < 6 then
            table.insert(sections, cleanH2)
          end
        end
      elseif not skipSection then
        if h3 then
          local cleanH3 = cleanInlineMarkdown(h3)
          if cleanH3 ~= "" then
            currentHeading = cleanH3
            if not isChronological and #items < 4 then
              table.insert(items, { kind = "subhead", text = utf8Truncate(cleanH3, 36) })
            end
          end
        elseif string.startsWith(t, ">") then
          local q = cleanInlineMarkdown(t:gsub("^>+%s*", ""))
          if not isNoiseLine(q) then
            if not quote then
              quote = utf8Truncate(q, 110)
            end
            table.insert(searchParts, q)
          end
        elseif string.startsWith(t, "|") or t == "" or t == "---" or t == "***" or string.startsWith(t, "${") then
          -- skip tables, dividers, and directives
        else
          local taskMark, taskBody = t:match("^[-*]%s+%[([ xX])%]%s+(.+)$")
          if taskMark and taskBody then
            tasksTotal = tasksTotal + 1
            local isDone = (taskMark == "x" or taskMark == "X")
            if isDone then tasksDone = tasksDone + 1 end
            local cleaned = cleanInlineMarkdown(taskBody)
            if not isNoiseLine(cleaned) then
              table.insert(searchParts, cleaned)
              local entryItem = {
                kind = "task",
                done = isDone,
                text = utf8Truncate(cleaned, 66),
                heading = currentHeading,
              }
              table.insert(allBullets, entryItem)
              if not isChronological and #items < 4 then
                table.insert(items, entryItem)
              end
            end
          else
            local bulletBody = t:match("^[-*]%s+(.+)$") or t:match("^%d+%.%s+(.+)$")
            if bulletBody then
              local cleaned = cleanInlineMarkdown(bulletBody)
              if not isNoiseLine(cleaned) then
                table.insert(searchParts, cleaned)
                local entryItem = {
                  kind = "bullet",
                  text = utf8Truncate(cleaned, 66),
                  heading = currentHeading,
                }
                table.insert(allBullets, entryItem)
                if not isChronological and #items < 4 then
                  table.insert(items, entryItem)
                end
              end
            else
              local cleaned = cleanInlineMarkdown(t)
              if not isNoiseLine(cleaned) then
                table.insert(searchParts, cleaned)
                if not lead then
                  lead = utf8Truncate(cleaned, 128)
                end
              end
            end
          end
        end
      end
    end
  end

  -- 随想流与月度日志按时间追加在文末：倒取最新 3 条并准确标注所属日期小标题
  if isChronological and #allBullets > 0 then
    items = {}
    local stopIdx = math.max(1, #allBullets - 2)
    local lastHead = nil
    for idx = #allBullets, stopIdx, -1 do
      local b = allBullets[idx]
      if b.heading and b.heading ~= "" and b.heading ~= lastHead then
        table.insert(items, { kind = "subhead", text = utf8Truncate(b.heading, 32) })
        lastHead = b.heading
      end
      table.insert(items, b)
    end
  end

  -- 优先读取可选 YAML summary 字段（零推理成本承接 Agent 预生成一句话导读）
  local summary = nil
  if type(p.summary) == "string" then
    local cleanedSummary = cleanInlineMarkdown(p.summary)
    if cleanedSummary ~= "" then
      summary = utf8Truncate(cleanedSummary, 128)
      table.insert(searchParts, cleanedSummary)
    end
  end

  local tags = {}
  if type(p.tags) == "table" then
    for _, tg in ipairs(p.tags) do
      if type(tg) == "string" and tg ~= "" and tg ~= "page" then
        table.insert(tags, tg)
      end
    end
  end

  local updatedStr = type(p.updated) == "string" and p.updated or ""
  local shortDate = updatedStr
  if #updatedStr == 10 and string.sub(updatedStr, 5, 5) == "-" then
    shortDate = string.sub(updatedStr, 6, 10)
  end

  local previewMd = body
  local isTruncated = false
  if #previewMd > 4200 then
    previewMd = utf8Truncate(previewMd, 1600)
    isTruncated = true
  end

  local titleFinal = title or (type(p.displayName) == "string" and p.displayName ~= "" and p.displayName) or basename(p.name)
  local searchBlob = string.lower(table.concat({
    titleFinal,
    p.name or "",
    tostring(p.domain or ""),
    noteType,
    table.concat(tags, " "),
    table.concat(sections, " "),
    table.concat(searchParts, " "),
  }, " "))

  local entry = {
    stamp = stamp,
    name = p.name,
    title = titleFinal,
    type = noteType,
    isChronological = isChronological,
    status = type(p.status) == "string" and p.status or "active",
    domain = type(p.domain) == "string" and p.domain or "",
    updated = updatedStr,
    shortDate = shortDate,
    lastModified = tonumber(p.lastModified) or 0,
    tags = tags,
    summary = summary,
    quote = quote,
    lead = lead,
    items = items,
    sections = sections,
    lineCount = lineCount,
    tasksDone = tasksDone,
    tasksTotal = tasksTotal,
    hasMermaid = hasMermaid,
    previewMd = previewMd,
    isTruncated = isTruncated,
    searchBlob = searchBlob,
  }

  butea._boardCache[cacheKey] = entry
  return entry
end

local function estimateCardHeight(card, density, isExpanded)
  if isExpanded then
    return 520
  end
  if density == "clean" then
    local h = 152
    if card.summary or ((not card.isChronological) and (card.quote or card.lead)) then
      h = h + 64
    elseif #card.items > 0 then
      h = h + (#card.items * 26)
    end
    return h
  end
  local h = 176
  if card.summary or card.quote or card.lead then h = h + 66 end
  h = h + (#card.items * 26)
  if #card.sections > 0 then h = h + 34 end
  return h
end

local function computeColCount(width)
  if width >= 1340 then return 4 end
  if width >= 860 then return 3 end
  if width >= 560 then return 2 end
  return 1
end

local function loadAllCards()
  local pages = query[[from p = index.contentPages()]]
  local cards = {}
  for _, p in ipairs(pages) do
    if isBoardNote(p) then
      table.insert(cards, parseNoteContent(p))
    end
  end
  return cards
end

local function hasTextSelection()
  local ok, txt = pcall(function()
    local sel = js.window.getSelection()
    return sel and sel.toString() or ""
  end)
  return ok and type(txt) == "string" and txt ~= ""
end

function butea.board()
  local state = butea._boardState
  local okSaved, saved = pcall(clientStore.get, "butea.board.prefs.v2")
  if okSaved and type(saved) == "table" and not state._hydrated then
    if saved.density == "clean" or saved.density == "detail" then
      state.density = saved.density
    end
    if type(saved.onlyActive) == "boolean" then
      state.onlyActive = saved.onlyActive
    end
    if saved.sort == "updated" or saved.sort == "folder" or saved.sort == "title" then
      state.sort = saved.sort
    end
    state._hydrated = true
  end
  if state.density ~= "clean" and state.density ~= "detail" then
    state.density = "clean"
  end

  local function savePrefs()
    pcall(clientStore.set, "butea.board.prefs.v2", {
      density = state.density,
      onlyActive = state.onlyActive,
      sort = state.sort,
    })
  end

  local allCards = loadAllCards()
  local hasArchived = false
  for _, c in ipairs(allCards) do
    if c.status == "archived" then
      hasArchived = true
      break
    end
  end

  local root = dom.div { class = "butea-board" }
  local headerEl = dom.div { class = "butea-board__header" }
  local masonryHost = dom.div { class = "butea-board__masonry-host" }
  root.appendChild(headerEl)
  root.appendChild(masonryHost)

  local currentCols = 3
  local searchTimer = nil
  local renderBody -- forward declaration

  local function getFilteredCards()
    local q = string.lower(trim(state.search or ""))
    local result = {}
    local typeCounts = { all = 0 }
    for _, t in ipairs(TYPE_ORDER) do typeCounts[t] = 0 end

    for _, c in ipairs(allCards) do
      local passStatus = (not state.onlyActive) or (c.status ~= "archived")
      local passTag = (not state.tagFilter)
        or (c.domain == state.tagFilter)
        or table.includes(c.tags, state.tagFilter)
      local passSearch = (q == "") or (string.find(c.searchBlob, q, 1, true) ~= nil)

      if passStatus and passTag and passSearch then
        typeCounts.all = typeCounts.all + 1
        typeCounts[c.type] = (typeCounts[c.type] or 0) + 1
        if state.typeFilter == "all" or c.type == state.typeFilter then
          table.insert(result, c)
        end
      end
    end

    table.sort(result, function(a, b)
      if state.sort == "folder" then
        if a.name ~= b.name then return a.name < b.name end
      elseif state.sort == "title" then
        if a.title ~= b.title then return a.title < b.title end
      else
        if a.updated ~= b.updated then return a.updated > b.updated end
        if a.lastModified ~= b.lastModified then return a.lastModified > b.lastModified end
      end
      return a.name < b.name
    end)

    return result, typeCounts
  end

  local function buildItemRows(items, maxCount)
    local listEl = dom.div { class = "butea-card__list" }
    local shown = 0
    for _, it in ipairs(items) do
      if shown >= maxCount then break end
      if it.kind == "subhead" then
        listEl.appendChild(dom.div {
          class = "butea-card__subhead",
          dom.text(it.text),
        })
      elseif it.kind == "task" then
        listEl.appendChild(dom.div {
          class = { "butea-card__row", it.done and "is-done" },
          dom.span { class = "butea-card__bullet", dom.text(it.done and "✓" or "○") },
          dom.span { dom.text(utf8Truncate(it.text, 52)) },
        })
        shown = shown + 1
      else
        listEl.appendChild(dom.div {
          class = "butea-card__row",
          dom.span { class = "butea-card__bullet", dom.text("·") },
          dom.span { dom.text(utf8Truncate(it.text, 52)) },
        })
        shown = shown + 1
      end
    end
    return listEl, shown
  end

  local function buildCardEl(c)
    local meta = TYPE_META[c.type] or TYPE_META.knowledge
    local isDetail = (state.density == "detail")
    local isExpanded = (state.expanded[c.name] == true)
    local isArchived = (c.status == "archived")

    local function openPage(e)
      if e and e.stopPropagation then e.stopPropagation() end
      editor.navigate(c.name)
    end

    local bodyChildren = {}
    if not isExpanded then
      if not isDetail then
        -- 简洁模式：只保留最核心的一块封面索引
        local coverSummary = c.summary
        if not coverSummary and not c.isChronological then
          coverSummary = c.quote or c.lead
        end

        if coverSummary then
          if c.quote and not c.summary and not c.isChronological then
            table.insert(bodyChildren, dom.blockquote {
              class = "butea-card__quote",
              dom.text(coverSummary),
            })
          else
            table.insert(bodyChildren, dom.p {
              class = "butea-card__lead",
              dom.text(coverSummary),
            })
          end
        elseif #c.items > 0 then
          local listEl, shown = buildItemRows(c.items, 3)
          if shown > 0 then
            table.insert(bodyChildren, listEl)
          end
        end
      else
        -- 详细模式：摘要 + 要点 + 章节脉络
        if c.summary then
          table.insert(bodyChildren, dom.p {
            class = "butea-card__lead",
            dom.text(c.summary),
          })
        else
          if c.quote then
            table.insert(bodyChildren, dom.blockquote {
              class = "butea-card__quote",
              dom.text(c.quote),
            })
          end
          if c.lead and not c.isChronological then
            table.insert(bodyChildren, dom.p {
              class = "butea-card__lead",
              dom.text(c.lead),
            })
          end
        end

        if #c.items > 0 then
          local listEl, shown = buildItemRows(c.items, 3)
          if shown > 0 then
            table.insert(bodyChildren, listEl)
          end
        end

        if #c.sections > 0 then
          local secWrap = dom.div { class = "butea-card__sections" }
          local maxSec = math.min(#c.sections, 3)
          for i = 1, maxSec do
            secWrap.appendChild(dom.span {
              class = "butea-card__section-chip",
              dom.text(utf8Truncate(c.sections[i], 18)),
            })
          end
          if #c.sections > maxSec then
            secWrap.appendChild(dom.span {
              class = "butea-card__section-chip",
              dom.text("+" .. tostring(#c.sections - maxSec)),
            })
          end
          table.insert(bodyChildren, secWrap)
        end
      end
    else
      -- 页内安全只读速览（evaluate = false，不触发内部 Lua 表达式）
      local expWrap = dom.div {
        class = "butea-card__expanded",
        onclick = function(e) e.stopPropagation() end,
        widget.markdown(c.previewMd, { evaluate = false }),
        dom.div {
          class = "butea-card__expanded-foot",
          dom.span {
            dom.text(c.isTruncated
              and ("共 " .. tostring(c.lineCount) .. " 行，已展示前段内容")
              or (c.name)),
          },
          dom.button {
            type = "button",
            class = "butea-card__open-link",
            onclick = openPage,
            dom.text("打开全文 →"),
          },
        },
      }
      table.insert(bodyChildren, expWrap)
    end

    -- 标签胶囊：简洁最多 2 个，详细最多 3 个
    local tagEls = {}
    local maxTags = isDetail and 3 or 2
    for i = 1, math.min(#c.tags, maxTags) do
      local tg = c.tags[i]
      table.insert(tagEls, dom.button {
        type = "button",
        class = { "butea-card__tag", state.tagFilter == tg and "is-active" },
        onclick = function(e)
          e.stopPropagation()
          if state.tagFilter == tg then
            state.tagFilter = nil
          else
            state.tagFilter = tg
          end
          renderBody()
        end,
        dom.text("#" .. tg),
      })
    end

    local statText = nil
    if c.tasksTotal > 0 then
      statText = tostring(c.tasksDone) .. "/" .. tostring(c.tasksTotal)
    elseif isDetail and c.hasMermaid then
      statText = "含拓扑图"
    end

    return dom.article {
      class = {
        "butea-card",
        meta.cls,
        isArchived and "is-archived",
      },
      onclick = function(e)
        if hasTextSelection() then return end
        openPage(e)
      end,
      dom.div {
        class = "butea-card__meta",
        dom.div {
          class = "butea-card__meta-left",
          dom.span { class = "butea-card__type-badge", dom.text(meta.label) },
          c.domain ~= "" and dom.span {
            class = "butea-card__domain",
            title = "按领域筛选：" .. c.domain,
            onclick = function(e)
              e.stopPropagation()
              if state.tagFilter == c.domain then
                state.tagFilter = nil
              else
                state.tagFilter = c.domain
              end
              renderBody()
            end,
            dom.text(c.domain),
          },
        },
        dom.div {
          class = "butea-card__meta-right",
          isArchived and dom.span { class = "butea-card__archived-pill", dom.text("归档") },
          c.shortDate ~= "" and dom.span {
            class = "butea-card__date",
            title = "更新于 " .. c.updated,
            dom.text(c.shortDate),
          },
        },
      },
      dom.div {
        class = "butea-card__head",
        title = not isDetail and c.name or nil,
        dom.h3 { class = "butea-card__title", dom.text(c.title) },
        isDetail and dom.div { class = "butea-card__path", dom.text(c.name) },
      },
      #bodyChildren > 0 and dom.div {
        class = "butea-card__body",
        bodyChildren,
      },
      dom.div {
        class = "butea-card__footer",
        dom.div { class = "butea-card__tags", tagEls },
        dom.div {
          class = "butea-card__actions",
          statText and dom.span { class = "butea-card__stat", dom.text(statText) },
          dom.button {
            type = "button",
            class = "butea-card__text-btn",
            onclick = function(e)
              e.stopPropagation()
              state.expanded[c.name] = not isExpanded
              renderBody()
            end,
            dom.text(isExpanded and "收起" or "速览"),
          },
        },
      },
    }
  end

  local countSpan = dom.span { class = "butea-board__count" }
  local filtersEl = dom.div { class = "butea-board__filters" }
  local searchInput = dom.input {
    type = "text",
    class = "butea-board__search",
    placeholder = "搜索笔记、内容或标签...",
    value = state.search or "",
  }
  local clearBtn = dom.button {
    type = "button",
    class = "butea-board__search-clear",
    title = "清除搜索",
    style = { display = (state.search and state.search ~= "") and "inline-flex" or "none" },
    onclick = function()
      state.search = ""
      searchInput.value = ""
      renderBody()
      searchInput.focus()
    end,
    dom.text("×"),
  }

  searchInput.addEventListener("input", function(e)
    local val = e.target.value or ""
    clearBtn.style.display = (val ~= "") and "inline-flex" or "none"
    if searchTimer then js.window.clearTimeout(searchTimer) end
    searchTimer = js.window.setTimeout(function()
      state.search = val
      renderBody()
    end, 110)
  end)

  local sortBtns = {}
  local densityBtns = {}
  local activeToggleBtn = nil

  local function updateControlStates()
    for key, btn in pairs(sortBtns) do
      if state.sort == key then
        btn.classList.add("is-active")
      else
        btn.classList.remove("is-active")
      end
    end
    for key, btn in pairs(densityBtns) do
      if state.density == key then
        btn.classList.add("is-active")
      else
        btn.classList.remove("is-active")
      end
    end
    if activeToggleBtn then
      if state.onlyActive then
        activeToggleBtn.classList.add("is-active")
        activeToggleBtn.textContent = "仅活跃"
      else
        activeToggleBtn.classList.remove("is-active")
        activeToggleBtn.textContent = "含归档"
      end
    end
  end

  local function makeSortBtn(key, label)
    local btn = dom.button {
      type = "button",
      class = "butea-board__seg-btn",
      onclick = function()
        state.sort = key
        savePrefs()
        updateControlStates()
        renderBody()
      end,
      dom.text(label),
    }
    sortBtns[key] = btn
    return btn
  end

  local function makeDensityBtn(key, label)
    local btn = dom.button {
      type = "button",
      class = "butea-board__seg-btn",
      onclick = function()
        state.density = key
        savePrefs()
        updateControlStates()
        renderBody()
      end,
      dom.text(label),
    }
    densityBtns[key] = btn
    return btn
  end

  if hasArchived then
    activeToggleBtn = dom.button {
      type = "button",
      class = "butea-board__toggle-btn",
      onclick = function()
        state.onlyActive = not state.onlyActive
        savePrefs()
        updateControlStates()
        renderBody()
      end,
      dom.text("含归档"),
    }
  end

  local topRow = dom.div {
    class = "butea-board__top",
    dom.div {
      class = "butea-board__brand",
      dom.div {
        class = "butea-board__avatar",
        dom.img { src = OOP_PIXEL_URI, alt = "oOps" },
      },
      dom.div {
        class = "butea-board__title-row",
        dom.h2 { class = "butea-board__title", dom.text("知识看板") },
        countSpan,
      },
    },
    dom.div {
      class = "butea-board__controls",
      dom.div {
        class = "butea-board__search-wrap",
        searchInput,
        clearBtn,
      },
      dom.div {
        class = "butea-board__seg",
        makeSortBtn("updated", "最新"),
        makeSortBtn("folder", "目录"),
        makeSortBtn("title", "标题"),
      },
      dom.div {
        class = "butea-board__seg",
        makeDensityBtn("clean", "简洁"),
        makeDensityBtn("detail", "详细"),
      },
      activeToggleBtn,
    },
  }

  headerEl.appendChild(topRow)
  headerEl.appendChild(filtersEl)
  updateControlStates()

  renderBody = function()
    local filtered, typeCounts = getFilteredCards()
    if #filtered == #allCards then
      countSpan.textContent = string.format("%d 篇", #allCards)
    else
      countSpan.textContent = string.format("%d / %d 篇", #filtered, #allCards)
    end
    clearBtn.style.display = (state.search and state.search ~= "") and "inline-flex" or "none"

    -- 重绘分类筛选条
    filtersEl.innerHTML = ""
    for _, key in ipairs(TYPE_ORDER) do
      local meta = TYPE_META[key]
      local cnt = typeCounts[key] or 0
      if key == "all" or cnt > 0 or state.typeFilter == key then
        filtersEl.appendChild(dom.button {
          type = "button",
          class = { "butea-board__pill", state.typeFilter == key and "is-active" },
          onclick = function()
            state.typeFilter = key
            renderBody()
          end,
          key ~= "all" and dom.span {
            class = "butea-board__pill-dot",
            style = { ["background-color"] = meta.tone },
          },
          dom.span { dom.text(meta.label) },
          dom.span { class = "butea-board__pill-count", dom.text(tostring(cnt)) },
        })
      end
    end

    if state.tagFilter then
      filtersEl.appendChild(dom.button {
        type = "button",
        class = "butea-board__active-tag",
        title = "点击清除标签/领域筛选",
        onclick = function()
          state.tagFilter = nil
          renderBody()
        end,
        dom.text("#" .. state.tagFilter .. " ×"),
      })
    end

    -- 重绘瀑布流主体
    masonryHost.innerHTML = ""
    if #filtered == 0 then
      masonryHost.appendChild(dom.div {
        class = "butea-board__empty",
        dom.div { dom.text("当前筛选条件下没有匹配的笔记") },
        dom.button {
          type = "button",
          class = "butea-board__empty-btn",
          onclick = function()
            state.typeFilter = "all"
            state.tagFilter = nil
            state.search = ""
            state.onlyActive = false
            searchInput.value = ""
            updateControlStates()
            renderBody()
          end,
          dom.text("重置全部筛选"),
        },
      })
      return
    end

    local cols = math.max(1, math.min(currentCols, #filtered))
    local masonry = dom.div { class = "butea-board__masonry" }
    local colEls = {}
    local colHeights = {}
    for i = 1, cols do
      colEls[i] = dom.div { class = "butea-board__col" }
      colHeights[i] = 0
      masonry.appendChild(colEls[i])
    end

    -- 最短列优先分配，确保按排序从左到右阅读且列高均衡
    for _, c in ipairs(filtered) do
      local bestIdx = 1
      local bestH = colHeights[1]
      for i = 2, cols do
        if colHeights[i] < bestH then
          bestH = colHeights[i]
          bestIdx = i
        end
      end
      colEls[bestIdx].appendChild(buildCardEl(c))
      colHeights[bestIdx] = bestH + estimateCardHeight(c, state.density, state.expanded[c.name] == true)
    end

    masonryHost.appendChild(masonry)
  end

  local function syncWidthAndRender()
    if not root.isConnected then return end
    local w = root.clientWidth or 0
    if w <= 0 then return end
    local nextCols = computeColCount(w)
    if nextCols ~= currentCols then
      currentCols = nextCols
      renderBody()
    end
  end

  renderBody()

  -- 挂载后按实际宽度校准列数，并响应窗口或左侧目录树展开/收起导致的宽度变化
  local tries = 30
  local function onMount()
    if root.isConnected and (root.clientWidth or 0) > 0 then
      syncWidthAndRender()
      local roOk, ro = pcall(function()
        return js.new(js.window.ResizeObserver, function()
          if not root.isConnected then return end
          syncWidthAndRender()
        end)
      end)
      if roOk and ro then
        pcall(function() ro.observe(root) end)
      else
        local resizeTimer = nil
        js.window.addEventListener("resize", function()
          if not root.isConnected then return end
          if resizeTimer then js.window.clearTimeout(resizeTimer) end
          resizeTimer = js.window.setTimeout(syncWidthAndRender, 120)
        end)
      end
      return
    end
    tries = tries - 1
    if tries > 0 then
      js.window.setTimeout(onMount, 40)
    end
  end
  js.window.setTimeout(onMount, 0)

  return widget.htmlBlock(root)
end
```
