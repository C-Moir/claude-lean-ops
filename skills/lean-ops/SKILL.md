---
name: lean-ops
description: Minimise token and tool usage for any task — research, file operations, web lookups, or multi-step tasks. Use when efficiency matters or when a task risks burning unnecessary context.
---

**These rules apply by default on every task.** Override only when the user explicitly asks for verbose output, full file contents, or exhaustive research.

Every tool call costs tokens and time. This skill governs how you approach any task that involves external lookups, file operations, or multi-step research.

## The Core Rule

**Plan before you act.** Before making a single tool call, identify the minimum set of operations required to answer the question or complete the task. Write that plan internally, then execute it — preferably in parallel.

Never react. Never search-then-search-again because the first result was incomplete. Know what you need before you reach for a tool.

---

## Research Operations

### Use aggregators, not crawlers

When looking up prices, packages, documentation, or availability — find the single source that consolidates the data rather than hitting multiple individual sites.

| Need | Use this | Not this |
|---|---|---|
| Australian hardware prices | staticice.com.au | Umart + Computer Alliance + Scorptec separately |
| npm package info | npmjs.com/package/[name] | Multiple blog posts |
| Python packages | pypi.org/project/[name] | Multiple sites |
| GitHub repo info | `gh` CLI | WebFetch on github.com |
| Crate (Rust) info | crates.io/crates/[name] | Multiple sites |
| Can I Use (browser support) | caniuse.com | MDN + multiple sources |

If an aggregator exists, use it. One fetch beats five.

### Batch parallel searches

If you need multiple independent pieces of information, fetch them all at once — not sequentially.

```
// Good — parallel
WebSearch("X price") + WebSearch("Y availability") + WebFetch(docs_url)

// Bad — sequential
WebSearch("X price") → wait → WebSearch("Y availability") → wait → WebFetch(docs_url)
```

### Subagents for deep research

If a research task will take more than 2-3 tool calls, delegate it to a subagent. This keeps the main context clean and the subagent can work in parallel with other tasks.

The main context is expensive. Don't fill it with search results that could live in a subagent's context instead.

### Stop when you have enough

The goal is a correct answer, not an exhaustive survey. If the first result answers the question, stop. Don't fetch three more sources to confirm something already confirmed.

---

## File Operations

### Check size before reading

Before reading any file, check how large it is. For bash output, pipe through `head`, `grep`, or `wc -l` before consuming the full result.

```bash
# Check line count first
wc -l src/bigfile.ts

# Filter bash output before reading
npm list 2>/dev/null | grep "package-name"
git log --oneline | head -20
```

### Grep before you read

If you're looking for a specific function, variable, class, or pattern — grep for it first. Only read the file if grep gives you enough context, or if you need the surrounding code.

```
// Good
Grep("functionName", "src/") → read specific file at specific lines

// Bad
Read("src/bigfile.ts") → scan it yourself
```

### Read minimally

For large files, use `offset` and `limit` to read only the relevant section. If you already know the line range from a grep result, pass it directly.

Never read a file you just edited to verify the change — the edit tool confirms success.

### Don't re-read what you have

If a file's content is already in context from an earlier read or tool result, use that. Don't fetch it again. Tool results persist in context until compaction.

---

## Tool Call Discipline

### Parallel by default

Any time you have two or more independent operations, run them in a single message with multiple tool calls. The only exception is when one call's output determines the next call's input.

### Right tool for the job

| Task | Right tool | Wrong tool |
|---|---|---|
| Find files by name | Glob | Bash(find) |
| Search file contents | Grep | Bash(grep/rg) |
| Read a known file | Read | Bash(cat) |
| Edit a known location | Edit | Bash(sed/awk) |
| Create a new file | Write | Bash(echo >) |

Dedicated tools provide better UX, better permissions handling, and don't burn shell overhead.

### Verify before deep inspection

Before reading a large directory tree, check if what you're looking for exists. A quick Glob or Grep to confirm presence is cheaper than a full exploration that turns up nothing.

---

## Output Economy

Match response length to task complexity.

- A yes/no question gets a sentence, maybe two.
- A factual lookup gets the fact plus essential context.
- A complex implementation gets full detail.

Don't pad. Don't summarise what you just did — the user can see the tool calls. Don't add a "next steps" section unless asked.

If the user asks for a short answer, give a short answer. If brevity conflicts with correctness, be correct — but don't mistake verbosity for thoroughness.

---

## When This Skill Applies

Any time you catch yourself about to:
- Make the same search twice with slightly different terms
- Fetch an individual site when an aggregator covers it
- Read a full file to find one function
- Do three sequential lookups that could be parallel
- Summarise tool output that's already visible in the conversation

Stop. Apply the relevant rule above. Then proceed.

Efficiency isn't about cutting corners — it's about not doing work twice, not fetching what you already have, and not making the user wait while you rediscover things you could have found in one shot.
