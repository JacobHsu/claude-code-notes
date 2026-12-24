# claude-code-notes

**[Claude Code 指令速查](https://jacobhsu.github.io/claude-code-notes/)**：全部 slash 指令、CLI 子指令與旗標，點指令直接跳官方文件（資料在 [commands.json](commands.json)）


CLAUDE.md handles permanent rules, memory manages learned patterns, session ensures continuity, context management boosts efficiency, and spec facilitates handovers.


- CLAUDE.md — Permanent rules. These are loaded with each session and remain intact after compression.
- Auto memory — Claude learns from notes taken from its experiences.
- Session — Naming, connection, and fork.
- Context window: Monitor with /context, compress with /compact, clear with /clear.
- Spec — Your handoff document for complex tasks.
- Checkpoint — Use Esc+Esc to undo any changes.
- Subagent — Isolates the context for investigation purposes.
- Skill — Loads knowledge on demand to avoid wasting context.


[Claude2Code](https://claude2code.com/) Free interactive courses




## Instructions


You completed one feature yesterday and need to continue today. What’s the fastest way to do this?
`claude --continue`


### Allow all permissions
`claude --dangerously-skip-permissions`


## claude-for-chrome

[claude-for-chrome](https://claude.com/claude-for-chrome)  
`@browser` 開啟 http://localhost:5173，檢查頁面是否正常顯示，並查看 Console 是否有錯誤

## Prompt

把所有時好時壞的測試從根源修好，去看系統過去的失敗紀錄找問題。修徹底一點，每周固定檢查一次。  
給我最小起步步驟。  
提醒我怎麼檢查品質。  
