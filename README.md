# Claude Code Custom Statusline

Custom statusline cho Claude Code hiển thị đầy đủ thông tin: model, token usage, rate limits, cost tracking, performance metrics, git status.

[English](#english) | [Tiếng Việt](#tiếng-việt)

---

## English

### Preview

```
🤖 Opus 4.6 (1M context) │ ▰▰▰▰▱▱▱▱▱▱▱▱ 270k/1.0M (32%) │ ⌛ 3h left (3% used) │ ⏱️ week 34% ⟳ mar 20, 12:00 │ 💸 $5.84 │ 💰 $12.50/day │ $64.31/mon │ 📁 ~/project │ 🌿 main │ ⚡ high │ 🚀 33 tok/s │ ⏱ 5.6s │ 📝 +142 -38
```

### Features

| Icon | Description |
|------|-------------|
| 🤖 | Current model |
| ▰▱ | Context window progress bar |
| `270k/1.0M (32%)` | Tokens used / total context (adapts to model) |
| ⌛ | Time remaining in 5h window + usage % |
| ⏱️ | Weekly usage % + reset date |
| 💸 | Session cost — API-equivalent from actual tokens |
| 💰 `/day` | Total cost today — accumulated across all sessions |
| `/mon` | Monthly cost — accumulated over 30 days (real data, not estimated) |
| ⚡🐢⚙️ | Effort level (high/low/medium) |
| 🚀 | Output tokens per second |
| ⏱ | Average response time per turn |
| 📁 | Current directory |
| 🌿 | Git branch + status (unstaged, staged, ahead↑, behind↓) |
| 📝 | Lines added / removed in session |

### Cost Color Coding

| Metric | 🟢 Green | 🟡 Yellow | 🔴 Red |
|--------|---------|---------|--------|
| 💸 Session | < $10 | $10-30 | > $30 |
| 💰 Daily | < $10 | $10-30 | > $30 |
| /mon Monthly | < $100 | $100-200 | > $200 |

### API Pricing (per MTok)

| Model | Input | Cache Write | Cache Read | Output |
|-------|-------|-------------|------------|--------|
| Opus | $15 | $18.75 | $1.50 | $75 |
| Sonnet | $3 | $3.75 | $0.30 | $15 |
| Haiku | $0.80 | $1.00 | $0.08 | $4 |

### Cost Tracking

Cost is calculated from actual tokens × API pricing of the current model. Data stored at `~/.claude/cost-tracker.json`:

- Accumulates up to 30 days, auto-prunes old data
- Each session has a unique ID, no double-counting
- Persists across restarts

### Requirements

- macOS
- Node.js >= 18
- `jq` (`brew install jq`)
- Claude Code CLI
- Pro/Max subscription (for usage API)

### Installation

```bash
# 1. Extract
tar xzf claude-statusline.tar.gz

# 2. Run installer
bash statusline-pack/install.sh

# 3. Reload shell
source ~/.zshrc
```

The installer will ask for your project directories to clean statusLine overrides:

```
🔍 Cleaning existing projects...
Enter paths containing projects (Enter to skip, separate multiple paths with spaces):
e.g. /Volumes/DATA/project ~/Projects ~/Code
>
```

### What the Installer Does

1. Copies `statusline.cjs` + dependencies to `~/.claude/`
2. Creates `~/.claude/.ck.json` with `full` mode
3. Adds `statusLine` config to `~/.claude/settings.json`
4. Adds `PostToolUse` hook for auto-fix after `ck init`
5. Adds `ck()` wrapper to `~/.zshrc` for terminal `ck init` fix
6. Asks for project paths → removes `statusLine` overrides from existing projects

### ClaudeKit Compatibility (`ck init`)

`ck init` creates a project-level `statusLine` by default, overriding global config. The installer handles this:

- **Hook in Claude Code**: auto-removes `statusLine` + `statusline` from project after `ck init`
- **Wrapper in `.zshrc`**: auto-removes when running `ck init` from terminal

Edit statusline once (`~/.claude/statusline.cjs`) → applies to all projects.

### Display Modes

Edit `~/.claude/.ck.json`:

```json
{"statusline": "full"}      // Full info, single line (default)
{"statusline": "compact"}   // 2 lines, with progress bar
{"statusline": "minimal"}   // Single line, emoji only, no progress bar
{"statusline": "none"}      // Disabled
```

### File Structure

```
~/.claude/
├── statusline.cjs              # Main statusline script
├── .ck.json                    # Config: {"statusline": "full"}
├── cost-tracker.json           # Cost data (auto-generated, 30 days)
├── settings.json               # statusLine + hooks config
└── hooks/
    ├── post-ck-init-cleanup.sh # Auto-fix after ck init
    └── lib/
        ├── colors.cjs          # ANSI color utilities
        ├── ck-config-utils.cjs # Config loading
        ├── config-counter.cjs  # Config counter
        ├── git-info-cache.cjs  # Git info with cache
        └── transcript-parser.cjs # Session transcript parser
```

### Uninstall

```bash
# Remove files
rm ~/.claude/statusline.cjs ~/.claude/.ck.json ~/.claude/cost-tracker.json
rm ~/.claude/hooks/post-ck-init-cleanup.sh
rm -rf ~/.claude/hooks/lib

# Remove statusLine + hooks from settings.json
jq 'del(.statusLine) | del(.hooks)' ~/.claude/settings.json > /tmp/fix.json && cp /tmp/fix.json ~/.claude/settings.json

# Remove ck() wrapper from ~/.zshrc (manual)
# Find and delete block "# claude-statusline: ck wrapper" to closing "}"
```

---

## Tiếng Việt

### Preview

```
🤖 Opus 4.6 (1M context) │ ▰▰▰▰▱▱▱▱▱▱▱▱ 270k/1.0M (32%) │ ⌛ 3h left (3% used) │ ⏱️ week 34% ⟳ mar 20, 12:00 │ 💸 $5.84 │ 💰 $12.50/day │ $64.31/mon │ 📁 ~/project │ 🌿 main │ ⚡ high │ 🚀 33 tok/s │ ⏱ 5.6s │ 📝 +142 -38
```

### Thông tin hiển thị

| Icon | Mô tả |
|------|--------|
| 🤖 | Model đang sử dụng |
| ▰▱ | Progress bar context window |
| `270k/1.0M (32%)` | Token đã dùng / tổng context (tự adapt theo model) |
| ⌛ | Thời gian còn lại trong 5h window + % đã dùng |
| ⏱️ | Weekly usage % + ngày reset |
| 💸 | Session cost — API-equivalent từ token thực tế |
| 💰 `/day` | Tổng cost trong ngày — tích luỹ tất cả session |
| `/mon` | Monthly cost — tích luỹ 30 ngày (data thực tế, không ước tính) |
| ⚡🐢⚙️ | Effort level (high/low/medium) |
| 🚀 | Output tokens mỗi giây |
| ⏱ | Thời gian phản hồi trung bình mỗi turn |
| 📁 | Thư mục hiện tại |
| 🌿 | Git branch + status (unstaged, staged, ahead↑, behind↓) |
| 📝 | Lines added / removed trong session |

### Cost color coding

| Metric | 🟢 Xanh | 🟡 Vàng | 🔴 Đỏ |
|--------|---------|---------|--------|
| 💸 Session | < $10 | $10-30 | > $30 |
| 💰 Daily | < $10 | $10-30 | > $30 |
| /mon Monthly | < $100 | $100-200 | > $200 |

### Pricing theo model (per MTok)

| Model | Input | Cache Write | Cache Read | Output |
|-------|-------|-------------|------------|--------|
| Opus | $15 | $18.75 | $1.50 | $75 |
| Sonnet | $3 | $3.75 | $0.30 | $15 |
| Haiku | $0.80 | $1.00 | $0.08 | $4 |

### Cost tracking

Cost tính từ token thực tế × API pricing của model đang dùng. Data lưu tại `~/.claude/cost-tracker.json`:

- Tích luỹ tối đa 30 ngày, tự prune ngày cũ
- Mỗi session có ID riêng, không đếm trùng
- Không mất khi restart máy

### Yêu cầu

- macOS
- Node.js >= 18
- `jq` (`brew install jq`)
- Claude Code CLI
- Gói Pro/Max subscription (để có usage API)

### Cài đặt

```bash
# 1. Giải nén
tar xzf claude-statusline.tar.gz

# 2. Chạy installer
bash statusline-pack/install.sh

# 3. Reload shell
source ~/.zshrc
```

Installer sẽ hỏi đường dẫn chứa project để clean statusLine override:

```
🔍 Cleaning existing projects...
Nhập đường dẫn chứa project (Enter để bỏ qua, nhiều path cách nhau bằng dấu cách):
VD: /Volumes/DATA/project ~/Projects ~/Code
>
```

### Installer tự động làm gì?

1. Copy `statusline.cjs` + dependencies vào `~/.claude/`
2. Tạo `~/.claude/.ck.json` với mode `full`
3. Thêm `statusLine` config vào `~/.claude/settings.json`
4. Thêm hook `PostToolUse` để auto-fix sau `ck init`
5. Thêm `ck()` wrapper vào `~/.zshrc` để fix `ck init` từ terminal
6. Hỏi đường dẫn project → xoá `statusLine` override khỏi project hiện tại

### Tương thích với ClaudeKit (`ck init`)

`ck init` mặc định tạo `statusLine` riêng cho mỗi project, ghi đè global config. Installer đã xử lý vấn đề này:

- **Hook trong Claude Code**: tự xoá `statusLine` + `statusline` từ project sau `ck init`
- **Wrapper trong `.zshrc`**: tự xoá khi chạy `ck init` từ terminal

Sửa statusline 1 chỗ (`~/.claude/statusline.cjs`) → áp dụng mọi project.

### Đổi mode hiển thị

Sửa `~/.claude/.ck.json`:

```json
{"statusline": "full"}      // Đầy đủ, 1 dòng (mặc định)
{"statusline": "compact"}   // 2 dòng, có progress bar
{"statusline": "minimal"}   // 1 dòng, emoji only, không progress bar
{"statusline": "none"}      // Tắt
```

### Cấu trúc files

```
~/.claude/
├── statusline.cjs              # Main statusline script
├── .ck.json                    # Config: {"statusline": "full"}
├── cost-tracker.json           # Cost data (auto-generated, 30 ngày)
├── settings.json               # statusLine + hooks config
└── hooks/
    ├── post-ck-init-cleanup.sh # Auto-fix after ck init
    └── lib/
        ├── colors.cjs          # ANSI color utilities
        ├── ck-config-utils.cjs # Config loading
        ├── config-counter.cjs  # Config counter
        ├── git-info-cache.cjs  # Git info with cache
        └── transcript-parser.cjs # Session transcript parser
```

### Gỡ cài đặt

```bash
# Xoá files
rm ~/.claude/statusline.cjs ~/.claude/.ck.json ~/.claude/cost-tracker.json
rm ~/.claude/hooks/post-ck-init-cleanup.sh
rm -rf ~/.claude/hooks/lib

# Xoá statusLine + hooks từ settings.json
jq 'del(.statusLine) | del(.hooks)' ~/.claude/settings.json > /tmp/fix.json && cp /tmp/fix.json ~/.claude/settings.json

# Xoá ck() wrapper từ ~/.zshrc (thủ công)
# Tìm và xoá block "# claude-statusline: ck wrapper" đến hết "}"
```
