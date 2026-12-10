*This project has been created as part of the 42 curriculum by lucassil.*

# Libft

> Your very first own library.

## Description

**Libft** is the first project of the 42 curriculum. The goal is to build, from scratch, a static C library (`libft.a`) containing general-purpose functions that will be reused in all future C projects of the curriculum.

Writing these functions by hand helps to understand how the standard C library works internally, how memory is managed (allocation, ownership, freeing), and how to write clean, norm-compliant and robust C code.

The library is organised in three parts:

1. **Libc functions**: re-implementations of standard functions, with the same prototypes and behaviours as the originals, prefixed with `ft_`.
2. **Additional functions**: utilities that are not in the libc, or that exist in a different form (string manipulation, conversions, file-descriptor output).
3. **Linked list functions**: a small API to manipulate singly linked lists using the `t_list` structure.

### Library overview

#### Part 1 - Libc functions

| Category | Functions |
|---|---|
| Character classification (return `1` if match, `0` otherwise) | `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint` |
| Character conversion | `ft_toupper`, `ft_tolower` |
| String functions | `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup` |
| Memory functions | `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc` |
| Conversion | `ft_atoi` |

> `ft_calloc` follows the project rule: if `nmemb` or `size` is `0`, it returns a unique pointer that can be successfully passed to `free()`.

#### Part 2 - Additional functions

| Function | Description |
|---|---|
| `ft_substr` | Allocates and returns a substring of `s`, starting at index `start`, with a maximum length `len`. |
| `ft_strjoin` | Allocates and returns a new string resulting from the concatenation of `s1` and `s2`. |
| `ft_strtrim` | Allocates and returns a copy of `s1` with the characters in `set` removed from the beginning and the end. |
| `ft_split` | Splits `s` using `c` as delimiter. Returns a `NULL`-terminated array of independently allocated strings. |
| `ft_itoa` | Allocates and returns the string representation of an integer (negative numbers handled). |
| `ft_strmapi` | Applies `f(index, char)` to each character of `s` and returns a new string with the results. |
| `ft_striteri` | Applies `f(index, &char)` to each character of `s`, allowing in-place modification. |
| `ft_putchar_fd` | Writes a character to the given file descriptor. |
| `ft_putstr_fd` | Writes a string to the given file descriptor. |
| `ft_putendl_fd` | Writes a string followed by a newline to the given file descriptor. |
| `ft_putnbr_fd` | Writes an integer to the given file descriptor. |

#### Part 3 - Linked list

The following structure is declared in `libft.h`:

```c
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;
```

| Function | Description |
|---|---|
| `ft_lstnew` | Creates a new node with the given content; `next` is set to `NULL`. |
| `ft_lstadd_front` | Adds a node at the beginning of the list. |
| `ft_lstsize` | Counts the number of nodes in the list. |
| `ft_lstlast` | Returns the last node of the list. |
| `ft_lstadd_back` | Adds a node at the end of the list. |
| `ft_lstdelone` | Frees a node's content with `del`, then frees the node (not the next one). |
| `ft_lstclear` | Deletes and frees the given node and all its successors, then sets the list pointer to `NULL`. |
| `ft_lstiter` | Applies a function to the content of each node. |
| `ft_lstmap` | Applies a function to each node's content and builds a new list; uses `del` to clean up on allocation failure. |

### Technical choices

- Written in C, following the 42 Norm (`norminette`).
- Compiled with `cc -Wall -Wextra -Werror`.
- No global variables.
- Helper functions are declared `static` to limit their scope to their own file.
- The library is created with `ar` (`libtool` is forbidden).
- All heap-allocated memory is properly freed; functions must not crash (segfault, bus error, double free, etc.) except in cases of undefined behaviour.
- The `restrict` qualifier is not used in the prototypes, and `-std=c99` is not used.

## Instructions

### Project structure

All files are located at the root of the repository:

```
.
├── Makefile
├── libft.h
├── README.md
└── ft_*.c
```

### Compilation

```bash
make        # builds libft.a
make clean  # removes object files
make fclean # removes object files and libft.a
make re     # fclean + all
```

The Makefile provides at least the rules `$(NAME)`, `all`, `clean`, `fclean` and `re`, and does not relink unnecessarily.

### Usage

Include the header in your code:

```c
#include "libft.h"
```

Compile your program by linking against the library:

```bash
cc -Wall -Wextra -Werror main.c -L. -lft -o my_program
```

### Testing

Test programs are encouraged (they are not graded nor submitted). Note that on glibc systems, `strlcpy`, `strlcat` and `bzero` are not available by default; to compare your versions against the system ones, include `<bsd/string.h>` and compile with `-lbsd`.

### Norm check

```bash
norminette *.c libft.h
```

## Resources

### References

- `man` pages of the re-implemented functions (`man 3 strlen`, `man 3 memmove`, `man 3 calloc`, ...).
- [The C Programming Language](https://en.wikipedia.org/wiki/The_C_Programming_Language) - Kernighan & Ritchie.
- [GNU Make Manual](https://www.gnu.org/software/make/manual/)
- [`ar(1)` manual page](https://man7.org/linux/man-pages/man1/ar.1.html)
- [42 Norm](https://github.com/42School/norminette)
- [Beej's Guide to C Programming](https://beej.us/guide/bgc/)

### Use of AI

- This README's structure was drafted with the help of an AI assistant, based on the subject's README requirements, and then reviewed by the author(s).
- Understanding Concepts and Explanations of the expected behavior of some libc functions and their edge cases.
- Reviewing of the code.

*To be completed by the author(s): describe which tasks and which parts of the project AI was used for.*