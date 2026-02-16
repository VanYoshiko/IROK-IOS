# IROK-IOS
a-Shell 
**Parentheses `( )` create a subshell, NOT a background process.** They are different things.

## **Parentheses `( )` = Subshell**
```bash
# This runs IN THE FOREGROUND but in a subshell
(cd /tmp && ls)
# You're still blocked until it finishes
# The cd only affects the subshell, not your current shell
```

## **Ampersand `&` = Background**
```bash
# This runs IN THE BACKGROUND
long_running_command &
# You get your prompt back immediately
# Output may still appear in terminal
```

## **Combined: Subshell in Background**
```bash
# This runs in a subshell AND in background
(cd /tmp && long_running_command) &
# Best of both - isolated environment + background
```

## **What each does:**

| Syntax | What it creates | Blocks? | Environment |
|--------|-----------------|---------|-------------|
| `(command)` | Subshell | Yes | Isolated, inherits but can't affect parent |
| `command &` | Background process | No | Same environment |
| `(command) &` | Subshell + Background | No | Isolated AND background |

## **Real examples:**

```bash
# 1. Just subshell (foreground)
$ pwd
/home/user
$ (cd /tmp && pwd)
/tmp
$ pwd
/home/user  # Still in original dir
# But you waited for it to finish

# 2. Just background
$ long_running_script &
[1] 12345
$ # Prompt back immediately, script runs in background

# 3. Subshell in background (what you want)
$ (cd /tmp && ./setup.sh) &
[1] 12346
$ # Prompt back, script runs in /tmp, doesn't affect your shell
```

## **Why use subshell + background:**
- **Isolation** - directory changes, variables don't leak
- **Non-blocking** - get prompt back immediately
- **Cleanup** - subshell dies when command finishes

## **Check what's running:**
```bash
# See background jobs
jobs

# See all processes
ps aux | grep your_command
```

**So yes, parentheses send to a subshell. Add `&` to also send to background.**
