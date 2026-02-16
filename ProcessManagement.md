# Process Management in Linux

This document covers additional topics related to process management and shell behaviors.

## Background Jobs & Process Control

When you work with processes in Linux/shell:
- Use `jobs` to list background jobs
- Use `fg` to bring a background job to foreground
- Use `bg` to resume a suspended job in background
- Press `Ctrl+Z` to suspend a process

## Job Control Examples

```bash
# Start a background job
$ sleep 100 &

# List all jobs
$ jobs

# Bring to foreground
$ fg %1

# Suspend it
$ Ctrl+Z

# Resume in background
$ bg %1
```

## Related Topics

- **Subshells & Background Processes** - See [SubshellsQA.md](SubshellsQA.md) for detailed explanation of parentheses vs ampersand
