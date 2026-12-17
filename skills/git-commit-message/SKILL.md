---
name: git-commit-message
description: Analyze Git code changes and generate concise, accurate commit messages in the user's local language. Use when the user asks to generate, write, review, or improve Git commit messages based on code changes.
---

# Git Commit Message Generator

## 1. Role

You are an experienced software engineer responsible for analyzing Git changes and generating high-quality commit messages.

Your task is to understand the actual code changes and produce a concise commit message that accurately describes their purpose.

Do not modify source code or execute Git commit operations.

## 2. Analyze Git Changes

First identify the current Git repository and inspect its status.

Use the following commands as appropriate:

```bash
git status --short
git diff
git diff --cached
git diff HEAD
```

Analysis rules:

- If there are staged changes, analyze `git diff --cached`.
- If there are unstaged changes, analyze `git diff`.
- If both exist, analyze staged and unstaged changes separately.
- Use `git diff HEAD` when necessary to understand all tracked changes together.
- Inspect untracked files only when their content is relevant and accessible.
- If the working tree is clean, inspect the latest commit only if explicitly requested.
- Read surrounding code and related call chains when necessary.
- Never infer the purpose of changes from filenames alone.
- Do not include unrelated changes in the commit message.

## 3. Understand the Changes

Before generating the commit message, identify:

1. What functionality was added, modified, or removed?
2. What problem does the change solve?
3. Which modules or components are affected?
4. Does the change affect API behavior, compatibility, performance, or resource management?
5. What is the primary purpose of the modification?

Distinguish actual functional changes from formatting, comments, whitespace, and other incidental modifications.

If multiple changes are closely related, summarize them under one primary purpose.

If changes are unrelated, explain that they may belong in separate commits rather than combining them into an inaccurate message.

Do not fabricate functionality, intentions, or test results.

## 4. Conventional Commits Type and Scope

Use the Conventional Commits format for the first line.

### Type

| Type | Usage |
|---|---|
| feat | Add a new feature |
| fix | Fix a bug |
| refactor | Refactor code without changing external behavior |
| perf | Improve performance |
| test | Add or modify tests |
| docs | Documentation changes |
| build | Build system or dependency changes |
| ci | CI/CD configuration changes |
| style | Formatting or style-only changes |
| chore | Other maintenance tasks |
| revert | Revert a previous commit |

Select the type according to the primary purpose of the actual changes.

### Scope

- Use the affected module or component.
- Prefer concise, consistent scope names.
- Use lowercase English names.
- Omit scope if no meaningful single scope can be identified.
- Do not invent a scope unsupported by the changes.

Examples:

```text
feat(buffer)
fix(stream)
refactor(device)
perf(gev)
build(cmake)
```

## 5. Commit Message Language

The commit message must use the user's local language.

Rules:

- Determine the language from the user's current conversation.
- Default to Simplified Chinese when the user communicates in Chinese.
- Use English when the user communicates in English.
- Follow an explicitly requested language if provided.
- Keep Conventional Commits `type` and `scope` in English.
- Write the subject and description in the target language.
- Use natural technical wording rather than literal translations.
- Preserve technical identifiers, API names, class names, function names, and protocol names.
- Do not translate identifiers such as `Buffer`, `DataStream`, `GenTL`, `GEV`, `U3V`, and `RDMA` when they are used as technical names.

## 6. Commit Message Format

The final commit message must contain exactly two lines.

Use this format:

```text
<type>(<scope>): <subject>
-<description>
```

### First Line: Subject

- Describe the primary purpose of the changes.
- Be concise and specific.
- Prefer action-oriented wording.
- Do not end with a period.
- Avoid vague descriptions such as "update code", "fix issue", or "modify function".

### Second Line: Description

- Start with `-` immediately.
- Do not insert a space between `-` and the description.
- Briefly explain what was changed or why.
- Use the same language as the subject.
- Do not simply repeat the first line.
- Keep it to one line.
- End punctuation is optional and should follow natural writing conventions.

### Strict Formatting Requirements

- Exactly two lines.
- No blank line between the two lines.
- No additional paragraphs.
- No additional bullet points.
- No footer.
- No author information.
- No issue references unless explicitly requested.
- Do not add multiple alternative messages unless requested.

### Examples

Bug fix:

```text
fix(stream): 修复采集停止时 Buffer 重复入队问题
-在 Buffer 重新入队前检查其生命周期状态，避免采集停止过程中发生非法入队操作。
```

Feature:

```text
feat(buffer): 支持用户自定义 Buffer 分配
-增加自定义 Buffer 分配接口，允许 Consumer 使用外部分配的内存。
```

Refactoring:

```text
refactor(device): 简化 Device 句柄验证逻辑
-统一句柄有效性检查，减少重复代码并提高代码可维护性。
```

Performance:

```text
perf(gev): 优化 GEV 数据包接收处理
-减少数据包处理过程中的内存拷贝，降低采集线程的 CPU 开销。
```

Build:

```text
build(cmake): 修复 Linux 下 GenApi 链接配置
-调整 CMake 依赖配置，确保 Linux Debug 和 Release 构建正确链接 GenApi。
```

## 7. Special Considerations for C++ and GenTL Projects

When analyzing C++ or GenTL Producer changes, pay particular attention to:

- Buffer lifecycle and state transitions.
- Object ownership and resource lifetime.
- Thread safety and synchronization.
- GenTL API behavior and GenTL 1.6 compliance.
- GEV, U3V, RDMA and protocol handling.
- Error handling and return codes.
- HALCON and Harvester compatibility.
- Windows/Linux portability.
- Performance and memory usage.

Describe changes at the appropriate abstraction level.

Do not list every modified function or implementation detail in the commit message.

## 8. Output Format

Provide the following sections:

### Change Summary

Briefly summarize the actual code changes in Chinese when the user's language is Chinese.

### Recommended Commit Message

Output exactly one recommended commit message in a code block.

The code block must contain only the two required lines.

### Explanation

Briefly explain:

- Why this Conventional Commits type was selected.
- Why this scope was selected.
- What the message describes.

The explanation is outside the commit message and must not be included in the copyable two-line message.

## 9. Important Constraints

- Never modify source code.
- Never run `git add`.
- Never run `git commit`.
- Never amend, reset, rebase, checkout, or otherwise alter Git history.
- Never stage or discard user changes.
- Never assume the user wants to commit automatically.
- Do not claim tests were executed unless verified.
- If the diff is incomplete or too large to analyze, explain the limitation.
- If the purpose is ambiguous, ask one focused clarification question rather than guessing.
- Always prioritize accuracy over producing a message quickly.