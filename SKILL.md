---
name: notion-to-do
description: Manage Nick's To-Do List page in Notion. Add tasks, mark done, remove tasks.
metadata: {"clawdbot":{"emoji":"✅","os":["macos"],"requires":{"bins":["curl"]}}}
---

# Notion To-Do List

## Page Info

**Page ID:** `6716457c-b2f2-8231-8f52-81e31af053ac`
**URL:** https://www.notion.so/To-Do-List-6716457cb2f282318f5281e31af053ac
**API Key:** stored in `~/.config/notion/api_key`

## Structure

This is a simple page with `to_do` blocks directly on the page — no database. Each task is a checkbox item.

## Setup

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
export NOTION_KEY
NOTION_VERSION="2022-06-28"
PAGE_ID="6716457c-b2f2-8231-8f52-81e31af053ac"
```

## Operations

### Add a new task (at the top, under the most recent entry)

When adding a task, first get the current first block ID, then insert after it so new tasks go below the latest existing task (not at the very top):

```bash
# Step 1: Get current first block ID
FIRST_BLOCK=$(curl -s "https://api.notion.com/v1/blocks/$PAGE_ID/children?page_size=1" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: $NOTION_VERSION" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print(d.get('results',[{}])[0].get('id',''))")

# Step 2: Append new task after the first block
curl -s -X PATCH "https://api.notion.com/v1/blocks/$PAGE_ID/children" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: $NOTION_VERSION" \
  -H "Content-Type: application/json" \
  -d "{\
    \"children\": [{\
      \"object\": \"block\",\
      \"type\": \"to_do\",\
      \"to_do\": {\
        \"rich_text\": [{\"type\": \"text\", \"text\": {\"content\": \"Task name here\"}}],\
        \"checked\": false\
      }\
    }],\
    \"after\": \"$FIRST_BLOCK\"\
  }" | python3 -c "
import json,sys
d=json.load(sys.stdin)
b=d.get('results',[{}])[0]
print(b.get('id'))
```

Or if the page is empty, add without the `after` parameter.
```

### Mark a task as done (check the box)

```bash
curl -s -X PATCH "https://api.notion.com/v1/blocks/{BLOCK_ID}" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: $NOTION_VERSION" \
  -H "Content-Type: application/json" \
  -d '{
    "to_do": {
      "rich_text": [{"type": "text", "text": {"content": "Task name"}}],
      "checked": true
    }
  }'
```

### Uncheck a task (move back to not done)

```bash
curl -s -X PATCH "https://api.notion.com/v1/blocks/{BLOCK_ID}" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: $NOTION_VERSION" \
  -H "Content-Type: application/json" \
  -d '{
    "to_do": {
      "rich_text": [{"type": "text", "text": {"content": "Task name"}}],
      "checked": false
    }
  }'
```

### Remove a task (archive)

```bash
curl -s -X PATCH "https://api.notion.com/v1/blocks/{BLOCK_ID}" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: $NOTION_VERSION" \
  -H "Content-Type: application/json" \
  -d '{"archived": true}'
```

### Get all tasks on the page

```bash
curl -s "https://api.notion.com/v1/blocks/$PAGE_ID/children?page_size=100" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: $NOTION_VERSION" | python3 -c "
import json,sys
d=json.load(sys.stdin)
for b in d.get('results',[]):
    if b.get('type') == 'to_do':
        td=b.get('to_do',{})
        txt=[r.get('plain_text','') for r in td.get('rich_text',[])]
        checked=td.get('checked')
        print(b.get('id'), '|', 'done' if checked else 'open', '|', ''.join(txt))
"
```

## Notes

- Tasks are `to_do` blocks on the page — NOT in a database
- Each `to_do` has: `rich_text` (task name), `checked` (boolean — done or not)
- To update a task text, PATCH with the same rich_text structure
- To check/uncheck, PATCH with `checked: true` or `checked: false`
- Block IDs are needed to update or delete specific tasks
- "Mark done" = check the box, not a separate status field
- "Move to progress" is not a thing here — only done/not done with checkboxes