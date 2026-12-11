# Minishell — A Small Unix Shell in C

A School 21 / 42 educational project exploring how a shell parses input, runs programs and connects their input and output. It includes a custom parser, built-in commands and a bundled C utility library, `libft`.

## Implemented features

- Interactive prompt and command history through GNU Readline.
- External commands resolved through `PATH` or an explicit path.
- Built-ins: `echo` with `-n`, `cd`, `pwd`, `export`, `unset`, `env` and `exit`.
- Single and double quotes, environment-variable expansion and `$?`.
- Pipelines with `|`, input/output redirection with `<`, `>` and `>>`, and heredocs with `<<`.
- Signal handling for the prompt and child processes; `Ctrl+D` exits the prompt.

The project implements a focused subset of shell behavior. Its command-line interface is interactive; it does not accept a script filename.

## Build on macOS

Requirements: Xcode Command Line Tools (`cc` and `make`), Homebrew and GNU Readline. The existing Makefile contains machine-specific Readline paths; override them when building:

```bash
git clone https://github.com/OlgaValieva/minishell.git
cd minishell
brew install readline
READLINE_PREFIX="$(brew --prefix readline)"
make \
  LIBREADLN="$READLINE_PREFIX/lib" \
  HREADLN="$READLINE_PREFIX/include" \
  CFLAGS="-Wall -Wextra -Werror -fcommon -I$READLINE_PREFIX/include"
./minishell
```

The build also compiles the bundled `libft`. The include flag makes Readline headers available during compilation; `-fcommon` accommodates the shared `g_exit` declaration in the original code.

`make clean` removes intermediate files; `make fclean` also removes the executable and library.

## Try it

Enter these commands one at a time at the minishell prompt:

```sh
pwd
export GREETING=hello
echo "$GREETING"
echo '$GREETING'
echo hello | wc -c
echo first > example.txt
echo second >> example.txt
cat < example.txt
echo $?
exit
```

This example exercises variable expansion, quoting, a pipeline and file redirection. The single-quoted expression stays literal; the redirection commands create `example.txt` in the current directory.

## Code map and learning focus

| Location | Responsibility |
| --- | --- |
| [src/main.c](src/main.c) | Prompt, history and interactive signal handlers |
| [src/parser.c](src/parser.c) and `src/parse_*.c` | Parse arguments, quotes, variables, pipes and redirections |
| [src/exec.c](src/exec.c) and `src/exec_*.c` | Launch commands, connect file descriptors and wait for processes |
| [src/bin_builtin.c](src/bin_builtin.c) and `src/bin_*.c` | Built-in commands and environment updates |
| [libft](libft) | String, memory and output utilities |

The project practices parsing, process creation with `fork`/`execve`, inter-process communication with `pipe`/`dup2`, environment management and manual memory ownership in C.

[Original project assignment](en.subject.pdf)
