# Minishell

Our own Unix shell, written in C as a team of two. A Hive Helsinki (42 network) project.

![Demo: variables, quotes, a pipe into a file, a here document and exit codes in minishell](docs/demo.gif)

```
minishell$ echo "hello $USER" | tr a-z A-Z > out.txt
minishell$ cat << EOF | wc -l
> one
> two
> EOF
2
```

## Features

- **A prompt with history,** using GNU readline.
- **Pipes** of any length: `cmd1 | cmd2 | cmd3`.
- **Redirections:** `<`, `>`, `>>`, and here documents with `<<`.
- **Quotes:** single quotes keep everything literal, and double quotes still expand variables.
- **Variables:** `$NAME`, and `$?` for the last exit status.
- **Commands** found through `PATH`, or given by a relative or absolute path.
- **Builtins:** `echo -n`, `cd`, `pwd`, `export`, `unset`, `env` and `exit`.
- **Signals like bash's:** Ctrl-C gives a new prompt, Ctrl-D exits, and Ctrl-\ does nothing at the prompt.
- **Exit codes** that match bash's, such as 127 for a command that isn't found.

## Build and run

You need GNU readline (on Ubuntu: `sudo apt install libreadline-dev`).

```bash
make
./minishell
```

## How it's put together

1. **Tokenizer:** splits the line into words and operators, minding the quotes.
2. **Syntax check:** catches mistakes like `| ls` or `ls >` before anything runs.
3. **Expansion and quote removal:** replaces `$VAR` and `$?`, then removes the quotes.
4. **Here documents:** read before execution, into temporary files.
5. **Execution plan:** one command per pipe segment, each with its own redirections.
6. **Executor:** creates the pipes, forks a process per command, sets up input and output with `dup2`, runs builtins or `execve`, and waits to collect the exit status.

## Who did what

- **Daniel Kwon (me):** execution, meaning the pipes, forks, redirections and waiting for exit codes, plus the builtins `echo`, `pwd`, `env`, `export`, `unset` and `exit`.
- **My teammate (losypenk):** the tokenizer, syntax check, expansion, here documents, signals, and the plan that hands each command to execution.

## What I learned

How a shell really runs a command, from the line you type to the processes it starts. I also learned how to split a large C program between two people, agreeing early on the data that passes from the parser to execution.
