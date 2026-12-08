*This project has been created as part of the 42 curriculum by alcacere.*

<div align="center">

# pipex

**Recreating the shell pipe `<` `|` `>` in C with `pipe`, `fork`, `dup2` and `execve`.**

![42 Madrid](https://img.shields.io/badge/42-Madrid-000000?style=flat-square&logo=42&logoColor=white)
![Language](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Norminette](https://img.shields.io/badge/norminette-passing-2ea44f?style=flat-square)
![Bonus](https://img.shields.io/badge/bonus-multi--pipe%20%2B%20here__doc-blueviolet?style=flat-square)

</div>

---

## Description

`pipex` behaves like this shell command:

```bash
< infile cmd1 | cmd2 > outfile
```

```bash
./pipex infile "cmd1" "cmd2" outfile
```

It is a first look at how a shell runs commands: it creates processes, connects them with a pipe, redirects file descriptors and finds each command's binary in `PATH`.

### How it works

```text
 infile ──► [ child 1: cmd1 ] ──pipe──► [ child 2: cmd2 ] ──► outfile
             stdin  = infile             stdin  = pipe read end
             stdout = pipe write end     stdout = outfile
```

1. Open `infile` (read-only) and `outfile` (create / truncate, mode `0644`).
2. Create a `pipe()` and `fork()` one child for each command.
3. In each child, `dup2()` the right ends onto `stdin` / `stdout`, close every unused fd, then resolve the command against the `PATH=` entry in `envp` and `execve()` it.
4. The parent closes its copies of the fds and waits for both children with `waitpid()`.

### Bonus

- **Any number of commands:** `./pipex_bonus infile "cmd1" "cmd2" … "cmdN" outfile` chains N processes through N‑1 pipes.
- **here_doc:** `./pipex_bonus here_doc LIMITER "cmd1" "cmd2" outfile` reads standard input until `LIMITER`, then appends the result to `outfile`, like `cmd1 << LIMITER | cmd2 >> outfile`.
- The exit code of the last command is returned, as a shell does.

## Instructions

pipex links against my [libft](https://github.com/alcacere/libft), which must sit in `./libft`:

```bash
git clone https://github.com/alcacere/pipex.git
cd pipex
git clone https://github.com/alcacere/libft.git libft
make          # builds ./pipex
make bonus    # builds ./pipex_bonus
```

```bash
./pipex infile "grep 42" "wc -l" outfile
# same as: < infile grep 42 | wc -l > outfile

./pipex_bonus infile "cat" "tr a-z A-Z" "rev" outfile

./pipex_bonus here_doc EOF "cat" "wc -w" outfile
```

## Project structure

```text
pipex/
├── Makefile
├── src/          # mandatory: pipex.c, pipex_utils.c, pipex_clean_up.c
└── bonus_src/    # multi-pipe pipeline and here_doc_handler.c
```

## Resources

- `man 2 pipe`, `man 2 fork`, `man 2 dup2`, `man 2 execve`, `man 2 waitpid`
- [Pipes, forks & dups — Rozie Codes](https://www.rozmichelle.com/pipes-forks-dups/)

**Use of AI:** this README was drafted with AI assistance from the repository's code and reviewed by the author. All code was written by the author.
