---
command: "Butea: Quick Scratch"
description: "Create a quick scratch note inside 00-inbox"
suggestedName: "00-inbox/note-${os.date('%Y-%m-%d-%H%M')}"
confirmName: true
frontmatter: |
  type: inbox
  status: active
  domain: workflow
  updated: ${os.date('%Y-%m-%d')}
  links: []
  tags:
    - scratch
tags: meta/template/page
priority: 20
---
# 随手便签 · ${os.date('%m-%d %H:%M')}

|^|
