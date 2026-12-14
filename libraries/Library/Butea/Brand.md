---
name: Library/Butea/Brand
description: Butea Wiki brand styling, hero banner and Crafted by Butea footer widgets.
---
Butea Studio x oOps 空间级视觉规范与组件定义。

```space-style
/* priority: 20 */
html {
  --editor-width: 740px;
}

/* 简体中文长文阅读与行距优化（严格作用域于主编辑器） */
#sb-main .cm-editor .cm-content {
  line-height: 1.85;
  letter-spacing: 0.015em;
  line-break: strict;
  overflow-wrap: break-word;
  hanging-punctuation: allow-end;
  text-rendering: optimizeLegibility;
  font-variant-numeric: tabular-nums;
}

#sb-main .cm-editor .cm-line {
  --sb-line-pad-y: 2.5px;
}

/* 标题层级呼吸感（仅用 padding，严禁用垂直 margin） */
#sb-main .cm-editor .cm-line.sb-line-h1 {
  font-size: 1.45em;
  letter-spacing: 0.01em;
  padding-top: 14px;
  padding-bottom: 6px;
  border-bottom: 1px solid var(--ui-surface-border-color);
}

#sb-main .cm-editor .cm-line.sb-line-h2 {
  font-size: 1.2em;
  letter-spacing: 0.01em;
  padding-top: 18px;
  padding-bottom: 4px;
}

#sb-main .cm-editor .cm-line.sb-line-h3 {
  font-size: 1.06em;
  padding-top: 12px;
  padding-bottom: 2px;
}

/* 引用块柔和底衬 */
#sb-main .cm-editor .cm-line.sb-line-blockquote {
  background-color: rgba(243, 240, 234, 0.55);
  padding-right: 12px;
}

html[data-sb-scheme="dark"] #sb-main .cm-editor .cm-line.sb-line-blockquote {
  background-color: rgba(32, 36, 38, 0.6);
}

/* Markdown 围栏代码块封装卡片（排除 widget iframe/hide 块） */
#sb-main .cm-editor .cm-line.sb-line-fenced-code:not(.sb-fenced-code-iframe):not(.sb-fenced-code-hide) {
  --sb-line-pad-y: 1px;
  font-size: 0.86em;
  line-height: 1.6;
  letter-spacing: 0;
  background-color: #EFECE4;
  border-left: 1px solid #DDD6C8;
  border-right: 1px solid #DDD6C8;
}

#sb-main .cm-editor .cm-line:not(.sb-line-fenced-code) + .cm-line.sb-line-fenced-code:not(.sb-fenced-code-iframe):not(.sb-fenced-code-hide),
#sb-main .cm-editor .cm-line.sb-line-fenced-code:not(.sb-fenced-code-iframe):not(.sb-fenced-code-hide):first-child {
  border-top: 1px solid #DDD6C8;
  border-top-left-radius: 10px;
  border-top-right-radius: 10px;
  padding-top: 10px;
}

#sb-main .cm-editor .cm-line.sb-line-fenced-code:not(.sb-fenced-code-iframe):not(.sb-fenced-code-hide):has(+ .cm-line:not(.sb-line-fenced-code)),
#sb-main .cm-editor .cm-line.sb-line-fenced-code:not(.sb-fenced-code-iframe):not(.sb-fenced-code-hide):last-child {
  border-bottom: 1px solid #DDD6C8;
  border-bottom-left-radius: 10px;
  border-bottom-right-radius: 10px;
  padding-bottom: 10px;
}

html[data-sb-scheme="dark"] #sb-main .cm-editor .cm-line.sb-line-fenced-code:not(.sb-fenced-code-iframe):not(.sb-fenced-code-hide) {
  background-color: #1C2023;
  border-left-color: #2E3439;
  border-right-color: #2E3439;
}

html[data-sb-scheme="dark"] #sb-main .cm-editor .cm-line:not(.sb-line-fenced-code) + .cm-line.sb-line-fenced-code:not(.sb-fenced-code-iframe):not(.sb-fenced-code-hide),
html[data-sb-scheme="dark"] #sb-main .cm-editor .cm-line.sb-line-fenced-code:not(.sb-fenced-code-iframe):not(.sb-fenced-code-hide):first-child {
  border-top-color: #2E3439;
}

html[data-sb-scheme="dark"] #sb-main .cm-editor .cm-line.sb-line-fenced-code:not(.sb-fenced-code-iframe):not(.sb-fenced-code-hide):has(+ .cm-line:not(.sb-line-fenced-code)),
html[data-sb-scheme="dark"] #sb-main .cm-editor .cm-line.sb-line-fenced-code:not(.sb-fenced-code-iframe):not(.sb-fenced-code-hide):last-child {
  border-bottom-color: #2E3439;
}

/* 行内代码胶囊 */
#sb-main .cm-editor .cm-line:not(.sb-line-fenced-code) .sb-code {
  font-size: 0.88em;
  letter-spacing: 0;
  background-color: #EFECE4;
  border: 1px solid #E2DDD3;
  border-radius: 5px;
  padding: 1px 5px;
}

html[data-sb-scheme="dark"] #sb-main .cm-editor .cm-line:not(.sb-line-fenced-code) .sb-code {
  background-color: #24292D;
  border-color: #33393E;
}

#sb-main .cm-editor .sb-frontmatter {
  border-radius: 12px;
  border: 1px solid var(--ui-surface-border-color);
  background: var(--tone-neutral-soft);
}

#sb-main .cm-editor table {
  border-radius: 10px;
  overflow: hidden;
  font-size: 0.92em;
  line-height: 1.55;
}

#sb-main .cm-editor table th,
#sb-main .cm-editor table td {
  padding: 8px 12px;
}

.butea-hero {
  font-family: var(--ui-font);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
  padding: 16px 20px;
  border-radius: 16px;
  background: var(--tone-neutral-soft);
  border: 1px solid var(--ui-surface-border-color);
  margin: 4px 0 8px;
}

.butea-hero__left {
  display: flex;
  align-items: center;
  gap: 14px;
}

.butea-hero__avatar {
  width: 52px;
  height: 52px;
  border-radius: 12px;
  background: #F3F0EA;
  border: 1px solid var(--ui-surface-border-color);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  overflow: hidden;
}

.butea-hero__avatar img {
  width: 44px;
  height: 44px;
  image-rendering: pixelated;
  display: block;
}

.butea-hero__title {
  font-size: 19px;
  font-weight: 700;
  color: var(--root-color);
  letter-spacing: -0.01em;
  line-height: 1.25;
}

.butea-hero__subtitle {
  font-size: 13px;
  color: var(--subtle-color);
  margin-top: 3px;
}

.butea-hero__stats {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.butea-stat {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 11px;
  border-radius: 9999px;
  background: var(--root-background-color);
  border: 1px solid var(--ui-surface-border-color);
  font-size: 12px;
  color: var(--subtle-color);
}

.butea-stat strong {
  color: var(--root-color);
  font-weight: 700;
}

.butea-stat--accent strong {
  color: var(--ui-accent-color);
}

.butea-footer {
  font-family: var(--ui-font);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
  padding-top: 12px;
  margin-top: 8px;
  border-top: 1px solid var(--ui-surface-border-color);
}

.butea-pill {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 5px 14px 5px 7px;
  border-radius: 9999px;
  background: var(--tone-neutral-soft);
  border: 1px solid var(--ui-surface-border-color);
  color: var(--root-color);
  font-size: 13px;
  font-weight: 600;
}

.butea-pill__avatar {
  width: 26px;
  height: 26px;
  border-radius: 9999px;
  background: #F3F0EA;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 2px;
  box-sizing: border-box;
}

.butea-pill__avatar img {
  width: 100%;
  height: 100%;
  image-rendering: pixelated;
  display: block;
}

.butea-footer__hint {
  font-size: 12px;
  color: var(--subtle-color);
}
```

```space-lua
butea = butea or {}

local OOP_PIXEL_URI = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyOCAyOCIgd2lkdGg9IjI0MCIgaGVpZ2h0PSIyNDAiIHJvbGU9ImltZyIgYXJpYS1sYWJlbD0ib09wcyBGYXZpY29uIChXYXJtIFBhcGVyIFRpbGUpIj4KICA8dGl0bGU+b09wcyBGYXZpY29uIChXYXJtIFBhcGVyIFRpbGUpPC90aXRsZT4KICA8cmVjdCB3aWR0aD0iMjgiIGhlaWdodD0iMjgiIHJ4PSI2IiBmaWxsPSIjRjNGMEVBIi8+CiAgPHBhdGggZmlsbD0iI0ZGNUEwNSIgZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNNyA0SDhWNUg5VjNIMTFWNEgxMlY1SDEzVjNIMTVWNUgxNlY3SDE3VjZIMTlWN0gxOFY4SDlWN0g4VjZIN1oiLz4KICA8cGF0aCBmaWxsPSIjNUM3NTQ0IiBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0xNyA0SDE4VjNIMjBWNUgxOVY2SDE4VjVIMTdaTTIxIDVIMjJWNEgyNFY2SDIzVjdIMjFaIi8+CiAgPHBhdGggZmlsbD0iIzIwMjQyNiIgZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNNiAxNkg3VjExSDhWMTBIOVY5SDExVjhIMTNWOUgxOVYxMEgyMFYxMUgyMVYxNkgyMlYxOUgyMVYyMEgyMFYxOEgxOVYyMEgyMFYyMkgxOVYyNEgxNlYyM0gxNVYyMkgxM1YyM0gxMlYyNEg5VjIySDhWMjBIOVYxOEg4VjIwSDdWMTlINlpNMTAgMTJWMTRIMTJWMTJaTTE2IDEyVjE1SDE4VjEyWiIvPgo8L3N2Zz4K"

local function isUserContent(p)
  if p.name == "index" or p.name == "board" then return false end
  if string.startsWith(p.name, "Library/") then return false end
  if string.startsWith(p.name, "_templates/") then return false end
  if string.find(p.name, "/README$") then return false end
  return true
end

function butea.hero()
  local allPages = query[[from index.tag("page")]]
  local projects = 0
  local systems = 0
  local playbooks = 0
  local notes = 0

  for _, p in ipairs(allPages) do
    if isUserContent(p) then
      if p.type == "project" and p.status == "active" then
        projects = projects + 1
      elseif p.type == "system" and p.status == "active" then
        systems = systems + 1
      elseif p.type == "playbook" and p.status == "active" then
        playbooks = playbooks + 1
      elseif p.type == "knowledge" or p.type == "log" then
        notes = notes + 1
      end
    end
  end

  local html = string.format([[
    <div class="butea-hero">
      <div class="butea-hero__left">
        <div class="butea-hero__avatar">
          <img src="%s" alt="oOps" />
        </div>
        <div>
          <div class="butea-hero__title">Butea Wiki</div>
          <div class="butea-hero__subtitle">Rooted in the Forest. Crafted with Flame. · 单一真相源控制面板</div>
        </div>
      </div>
      <div class="butea-hero__stats">
        <span class="butea-stat butea-stat--accent"><strong>%d</strong> 活跃项目</span>
        <span class="butea-stat"><strong>%d</strong> 运行系统</span>
        <span class="butea-stat"><strong>%d</strong> 速查卡</span>
        <span class="butea-stat"><strong>%d</strong> 知识与日志</span>
      </div>
    </div>
  ]], OOP_PIXEL_URI, projects, systems, playbooks, notes)

  return widget.htmlBlock(html)
end

function butea.footer()
  local html = string.format([[
    <div class="butea-footer">
      <span class="butea-pill">
        <span class="butea-pill__avatar"><img src="%s" alt="oOps" /></span>
        <span>Crafted by Butea</span>
      </span>
      <span class="butea-footer__hint">Cmd + / 运行 Theme: Toggle Light/Dark 可随时切换暖纸 / 暗夜主题</span>
    </div>
  ]], OOP_PIXEL_URI)

  return widget.htmlBlock(html)
end
```
