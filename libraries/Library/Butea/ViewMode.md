---
name: Library/Butea/ViewMode
description: Butea Wiki read/edit dual viewing modes (butea.setViewMode, butea.toggleViewMode) with clean reading styling, floating mode dock, persistent device preference, and auto-edit on quick capture.
---
Butea Wiki 阅读 / 编辑双查看模式组件：默认进入纯净阅读模式（基于 SilverBullet 原生只读引擎 + 净版样式去噪 + 阅读态自动收起顶部 YAML 属性卡），提供右下角 `[ 阅读 | 编辑 ]` 悬浮切换胶囊、顶栏入口、快捷键与随手记自动解锁编辑联动。

```space-style
/* priority: 25 */

/* =========================================================
   阅读模式净版去噪（仅在 data-butea-mode="read" 生效）
   ========================================================= */
html[data-butea-mode="read"] #sb-main .cm-editor .cm-cursorLayer,
html[data-butea-mode="read"] #sb-main .cm-editor .cm-cursor {
  display: none !important;
}

html[data-butea-mode="read"] #sb-main .cm-editor .cm-content {
  caret-color: transparent;
}

html[data-butea-mode="read"] #sb-main .cm-editor input,
html[data-butea-mode="read"] #sb-main .cm-editor textarea {
  caret-color: auto;
}

html[data-butea-mode="read"] #sb-main .cm-editor .cm-activeLine {
  background-color: transparent !important;
}

html[data-butea-mode="read"] #sb-main .sb-line-handle,
html[data-butea-mode="read"] #sb-main .sb-selection-bubble,
html[data-butea-mode="read"] #sb-main .cm-editor .sb-widget-menu {
  display: none !important;
}

/* 阅读模式下自动隐藏顶部 YAML 属性卡（兼容 3.0.1 .sb-frontmatter-preview 与 .sb-frontmatter） */
html[data-butea-mode="read"] #sb-main .cm-editor .sb-frontmatter-preview,
html[data-butea-mode="read"] #sb-main .cm-editor .sb-frontmatter {
  max-height: 0 !important;
  min-height: 0 !important;
  overflow: hidden !important;
  padding-top: 0 !important;
  padding-bottom: 0 !important;
  margin-top: 0 !important;
  margin-bottom: 0 !important;
  border-width: 0 !important;
  opacity: 0 !important;
  pointer-events: none !important;
}

/* =========================================================
   右下角双段悬浮切换胶囊（#butea-mode-dock）
   ========================================================= */
#butea-mode-dock {
  position: fixed;
  right: 20px;
  bottom: calc(18px + env(safe-area-inset-bottom, 0px));
  z-index: 60;
  display: inline-flex;
  align-items: center;
  padding: 4px;
  border-radius: 9999px;
  font-family: var(--ui-font);
  background: rgba(250, 248, 245, 0.92);
  border: 1px solid var(--ui-surface-border-color);
  box-shadow: 0 4px 18px rgba(32, 36, 38, 0.10), 0 1px 3px rgba(32, 36, 38, 0.06);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  user-select: none;
  -webkit-user-select: none;
}

html[data-sb-scheme="dark"] #butea-mode-dock {
  background: rgba(32, 36, 38, 0.90);
  box-shadow: 0 6px 22px rgba(0, 0, 0, 0.36);
}

.butea-mode-dock__seg {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  border-radius: 9999px;
}

.butea-mode-dock__btn {
  height: 28px;
  padding: 0 11px;
  border: none;
  border-radius: 9999px;
  background: transparent;
  color: var(--subtle-color);
  font-family: var(--ui-font);
  font-size: 12px;
  font-weight: 500;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  cursor: pointer;
  transition: background-color 0.15s ease, color 0.15s ease, box-shadow 0.15s ease;
  white-space: nowrap;
}

.butea-mode-dock__btn:hover {
  color: var(--root-color);
}

.butea-mode-dock__btn--read.is-active {
  background: var(--tone-success-soft);
  color: var(--tone-success);
  font-weight: 600;
}

.butea-mode-dock__btn--edit.is-active {
  background: var(--ui-accent-color);
  color: var(--ui-accent-contrast-color);
  font-weight: 600;
  box-shadow: 0 1px 4px rgba(255, 90, 5, 0.25);
}

.butea-mode-dock__ico {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 13px;
  height: 13px;
  flex-shrink: 0;
}

.butea-mode-dock__ico svg {
  width: 13px;
  height: 13px;
  display: block;
}

@media (max-width: 680px) {
  #butea-mode-dock {
    right: 14px;
    bottom: calc(14px + env(safe-area-inset-bottom, 0px));
    padding: 3px;
  }
  .butea-mode-dock__btn {
    height: 27px;
    padding: 0 9px;
    font-size: 11.5px;
  }
}

@media print {
  #butea-mode-dock {
    display: none !important;
  }
}
```

```space-lua
-- priority: 25
butea = butea or {}
butea._viewModeState = butea._viewModeState or {
  mode = "read",
  hydrated = false,
}

local STORE_KEY = "butea.viewMode.v1"
local initializedInChunk = false
local dockEl = nil
local readBtn = nil
local editBtn = nil

local function isWritableSpace()
  return system.getMode() == "rw"
end

local function savePrefs()
  local st = butea._viewModeState
  pcall(clientStore.set, STORE_KEY, {
    mode = st.mode,
  })
end

local function syncDomAttributes()
  local st = butea._viewModeState
  local docEl = js.window.document.documentElement
  if not docEl then return end
  local modeVal = isWritableSpace() and st.mode or "read"
  docEl.setAttribute("data-butea-mode", modeVal)
  docEl.removeAttribute("data-butea-meta")
end

local function makeIconSpan(iconName)
  local ok, ico = pcall(widget.icon, iconName)
  if ok and ico then
    return dom.span { class = "butea-mode-dock__ico", ico }
  end
  return nil
end

local function updateDockUi()
  if not dockEl or not dockEl.isConnected then return end
  local st = butea._viewModeState
  local writable = isWritableSpace()
  local isRead = (not writable) or (st.mode == "read")

  if readBtn then
    if isRead then
      readBtn.classList.add("is-active")
    else
      readBtn.classList.remove("is-active")
    end
  end

  if editBtn then
    if writable then
      editBtn.style.display = "inline-flex"
      if not isRead then
        editBtn.classList.add("is-active")
      else
        editBtn.classList.remove("is-active")
      end
    else
      editBtn.style.display = "none"
    end
  end
end

local function mountOrUpdateDock()
  local doc = js.window.document
  if not doc or not doc.body then return end

  if not dockEl or not dockEl.isConnected then
    local existing = doc.getElementById("butea-mode-dock")
    if existing then
      existing.remove()
    end

    readBtn = dom.button {
      type = "button",
      class = "butea-mode-dock__btn butea-mode-dock__btn--read",
      title = "阅读模式（点击链接与图表不展开源码）",
      onclick = function(e)
        if e and e.stopPropagation then e.stopPropagation() end
        if butea._viewModeState.mode ~= "read" then
          butea.setViewMode("read")
        end
      end,
      makeIconSpan("book-open"),
      dom.span { dom.text("阅读") },
    }

    editBtn = dom.button {
      type = "button",
      class = "butea-mode-dock__btn butea-mode-dock__btn--edit",
      title = "编辑模式（Cmd+Shift+E / Ctrl-Q E）",
      onclick = function(e)
        if e and e.stopPropagation then e.stopPropagation() end
        if butea._viewModeState.mode ~= "edit" then
          butea.setViewMode("edit")
        end
      end,
      makeIconSpan("pencil"),
      dom.span { dom.text("编辑") },
    }

    dockEl = dom.div {
      id = "butea-mode-dock",
      dom.div {
        class = "butea-mode-dock__seg",
        readBtn,
        editBtn,
      },
    }

    doc.body.appendChild(dockEl)
  end

  updateDockUi()
end

function butea.setViewMode(mode, opts)
  local st = butea._viewModeState
  local target = (mode == "edit") and "edit" or "read"
  if not isWritableSpace() then
    target = "read"
  end
  local isRead = (target == "read")

  st.mode = target
  editor.setUiOption("forcedROMode", isRead)
  editor.rebuildEditorState()

  if not isRead and not (opts and opts.noFocus) then
    pcall(editor.focus)
  end

  if not (opts and opts.persist == false) then
    savePrefs()
  end

  syncDomAttributes()
  mountOrUpdateDock()

  if not (opts and opts.silent) then
    editor.flashNotification(isRead and "已切至阅读模式" or "已切至编辑模式")
  end

  if isRead then
    return false
  end
end

function butea.toggleViewMode()
  if not isWritableSpace() then
    editor.flashNotification("当前空间为只读模式")
    return false
  end
  local nextMode = (butea._viewModeState.mode == "read") and "edit" or "read"
  return butea.setViewMode(nextMode)
end

function butea.ensureEditMode()
  if not isWritableSpace() then return end
  local ro = editor.getUiOption("forcedROMode")
  if butea._viewModeState.mode == "read" or ro == true then
    butea.setViewMode("edit", { silent = true })
  end
end

local function initViewMode()
  if initializedInChunk then
    syncDomAttributes()
    mountOrUpdateDock()
    return
  end
  initializedInChunk = true

  local st = butea._viewModeState
  local okSaved, saved = pcall(clientStore.get, STORE_KEY)
  if okSaved and type(saved) == "table" and (saved.mode == "read" or saved.mode == "edit") then
    st.mode = saved.mode
  else
    st.mode = "read"
  end

  if not isWritableSpace() then
    st.mode = "read"
  end
  st.hydrated = true

  local targetRead = (st.mode == "read")
  local currentRo = editor.getUiOption("forcedROMode")
  if currentRo ~= targetRead then
    butea.setViewMode(st.mode, { silent = true, persist = false, noFocus = true })
  else
    syncDomAttributes()
    mountOrUpdateDock()
  end
end

if isWritableSpace() then
  command.define {
    name = "Butea: Toggle Read/Edit Mode",
    icon = "book-open",
    key = { "Ctrl-q e", "Alt-e" },
    mac = { "Shift-Cmd-e", "Ctrl-q e" },
    run = butea.toggleViewMode,
  }

  command.define {
    name = "Butea: Read Mode",
    icon = "book-open",
    run = function()
      return butea.setViewMode("read")
    end,
  }

  command.define {
    name = "Butea: Edit Mode",
    icon = "pencil",
    run = function()
      return butea.setViewMode("edit")
    end,
  }

  actionButton.define {
    icon = "book-open",
    description = "切换阅读 / 编辑模式（Cmd+Shift+E / Ctrl-Q E）",
    command = "Butea: Toggle Read/Edit Mode",
    priority = 2.55,
    dropdown = false,
  }
end

event.listen {
  name = "system:ready",
  run = initViewMode,
}

event.listen {
  name = "editor:pageLoaded",
  run = function()
    local st = butea._viewModeState
    if st.hydrated then
      local ro = editor.getUiOption("forcedROMode")
      if ro == true then
        st.mode = "read"
      elseif ro == false then
        st.mode = "edit"
      end
    end
    syncDomAttributes()
    mountOrUpdateDock()
  end,
}

event.listen {
  name = "editor:pageCreating",
  run = function(e)
    if not isWritableSpace() then return end
    local name = e and e.data and e.data.name
    if type(name) == "string" and name ~= "" and not string.find(name, ":", 1, true) then
      butea.ensureEditMode()
    end
  end,
}

-- 热重载自举：System: Reload 后无需整页刷新即可重建并接管 #butea-mode-dock
js.window.setTimeout(function()
  if not initializedInChunk and js.window.document.querySelector("#sb-main .cm-editor") then
    initViewMode()
  end
end, 80)
```

```space-lua
-- priority: 5
if system.getMode() == "rw" then
  function toggleReadOnlyMode()
    return butea.toggleViewMode()
  end

  command.define {
    name = "Editor: Toggle Read Only Mode",
    run = toggleReadOnlyMode,
  }

  local buttons = config.get("actionButtons")
  if type(buttons) == "table" then
    for _, btn in ipairs(buttons) do
      if btn.icon == "lock" and btn.description == "Toggle read-only mode" then
        btn.run = toggleReadOnlyMode
      end
    end
  end
end
```
