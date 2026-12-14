---
command: "Butea: New Page"
description: "Create a formatted wiki page with 7-field YAML frontmatter"
suggestedName: "25-playbooks/"
confirmName: true
frontmatter: |
  type: playbook # 可选: project | system | playbook | knowledge | log | inbox
  status: active
  domain: workflow
  updated: ${os.date('%Y-%m-%d')}
  summary: ""
  links: []
  tags: []
tags: meta/template/page
priority: 20
---
# 页面标题

|^|

## 关联页面

- ${"[["}index${"]]"}
