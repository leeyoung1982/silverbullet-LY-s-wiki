---
command: "Butea: Thinking Pizza"
description: "Open or create this month's Thinking Pizza stream in 00-inbox"
suggestedName: "00-inbox/Thinking-pizza-${os.date('%Y-%m')}"
confirmName: false
openIfExists: true
frontmatter: |
  type: inbox
  status: active
  domain: workflow
  updated: ${os.date('%Y-%m-%d')}
  links: []
  tags:
    - thinking-pizza
    - ideas
tags: meta/template/page
priority: 20
---
# Thinking Pizza · ${os.date('%Y-%m')}

### ${os.date('%m-%d')}
- |^|
