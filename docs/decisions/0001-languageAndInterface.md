<!-- Date: 2026-11-30 -->
# 0001 Language and Interface

Status: Accepted

## Context
I need a tool that reads system logs, stores them, and shows alerts on my own laptop.
Learning experience so knowing every detail about it.

## Decision
- Python Due to preconceived knowledge 
- A terminal interface tui because of familiarity with nvim
- A read-only local web view on 127.0.0.1 ...

## Consequences
- Good: Familiarity, thats the most important part
- Bad: Python is slower than Go or Rust.
- Bad: two interfaces (TUI and web) are more work. The web view stays read-only to keep it small.
