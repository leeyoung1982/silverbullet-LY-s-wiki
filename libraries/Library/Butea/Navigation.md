---
name: Library/Butea/Navigation
description: Decimal-ordered collapsible folder tree (butea.tree), top-bar quick action buttons, and safe page delete actions.
---
```space-lua
-- priority: 20

local function isProtectedPage(pageName)
  if not pageName or pageName == "" then return true end
  if pageName == "index" or pageName == "board" or pageName == "AGENTS" then return true end
  if string.startsWith(pageName, "Library/") then return true end
  if string.startsWith(pageName, "_templates/") then return true end
  if string.find(pageName, "/README$") then return true end
  return false
end

local function deleteWikiPage(pageName)
  if isProtectedPage(pageName) then
    editor.flashNotification("核心骨架与系统页面受保护，不可直接删除：" .. tostring(pageName))
    return
  end
  if not editor.confirm("确定删除页面「" .. pageName .. "」？删除后可通过备份快照恢复。") then
    return
  end
  local current = editor.getCurrentPage()
  space.deletePage(pageName)
  editor.flashNotification("已删除页面：" .. pageName)
  if current == pageName then
    editor.navigate("index")
  end
end

view.define {
  name = "butea.tree",
  title = "目录树",
  placeholder = "过滤页面名称...",
  command = "Navigate: Butea Tree",
  menu = { location = "view", group = "1_views", order = 0, label = "目录树 (Butea)" },
  dock = "lhs",
  supportedDocks = { "lhs", "rhs", "modal", "bhs" },
  defaultOpen = true,
  refreshOn = { "index" },
  refreshOnOpen = true,
  segments = {
    { label = "Wiki", default = true, placeholder = "过滤目录或页面..." },
    { label = "Library", placeholder = "过滤系统库..." },
    { label = "All", placeholder = "过滤全部..." },
  },
  source = function(ctx)
    local seg = ctx.segment or "Wiki"
    local pages = query[[
      from p = index.tag("page")
      order by p.name asc
    ]]
    local rows = {}
    for _, p in ipairs(pages) do
      local isLib = string.startsWith(p.name, "Library/")
      local isTpl = string.startsWith(p.name, "_templates/")
      local include = false
      if seg == "All" then
        include = true
      elseif seg == "Library" then
        include = isLib or isTpl
      else
        include = (not isLib) and (not isTpl)
      end
      if include then
        table.insert(rows, {
          name = p.name,
          ref = p.name,
        })
      end
    end
    return rows
  end,
  presentation = {
    mode = "tree",
    foldersFirst = true,
    expandAll = false,
    row = {
      icon = function(obj)
        if obj.isFolder then
          return "folder"
        end
        return "file-text"
      end,
    },
  },
  actions = {
    {
      icon = "trash",
      label = "删除此页面",
      requireMode = "rw",
      when = function(obj)
        return obj and (not obj.isFolder) and (not isProtectedPage(obj.ref or obj.name))
      end,
      run = function(obj)
        deleteWikiPage(obj.ref or obj.name)
      end,
    },
  },
  onSelect = function(obj)
    if obj and not obj.isFolder then
      editor.navigate(obj.ref or obj.name)
    end
  end,
}

command.define {
  name = "Butea: Open Board",
  key = "Ctrl-q b",
  run = function()
    editor.navigate("board")
  end,
}

command.define {
  name = "Butea: Quick Thinking Pizza",
  key = "Ctrl-q p",
  run = function()
    if butea and butea.ensureEditMode then
      butea.ensureEditMode()
    end
    editor.invokeCommand("Butea: Thinking Pizza")
  end,
}

command.define {
  name = "Butea: Quick Scratch Note",
  key = { "Ctrl-q q", "Ctrl-q Ctrl-q" },
  opensInput = true,
  run = function()
    if butea and butea.ensureEditMode then
      butea.ensureEditMode()
    end
    editor.invokeCommand("Butea: Quick Scratch")
  end,
}

command.define {
  name = "Butea: Delete Current Page",
  run = function()
    deleteWikiPage(editor.getCurrentPage())
  end,
}

actionButton.define {
  icon = "folder-tree",
  description = "切换目录树 (butea.tree)",
  command = "Navigate: Butea Tree",
  priority = 2.6,
  dropdown = false,
}

actionButton.define {
  icon = "layout-grid",
  description = "知识瀑布流看板（Ctrl-Q B）",
  command = "Butea: Open Board",
  priority = 2.5,
  dropdown = false,
}

actionButton.define {
  icon = "flame",
  description = "Thinking Pizza（本月随想流 · Ctrl-Q P）",
  command = "Butea: Quick Thinking Pizza",
  priority = 2.4,
  dropdown = false,
}

actionButton.define {
  icon = "square-pen",
  description = "快速便签（写入 00-inbox · Ctrl-Q Q）",
  command = "Butea: Quick Scratch Note",
  priority = 2.2,
  dropdown = false,
}

actionButton.define {
  icon = "trash",
  description = "删除当前笔记",
  command = "Butea: Delete Current Page",
  priority = 0.8,
  readOnly = false,
  dropdown = true,
}
```
