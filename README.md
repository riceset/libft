<h1 align="center">libft</h1>

<p align="center"><b><i>A reusable C utility library developed during the 42 curriculum.</i></b></p>

<p align="center"><img src="docs/assets/demo.png" alt="Actual ft_split and ft_strlen demonstration, compiled and executed on Apple Silicon." width="760"></p>

*Actual ft_split and ft_strlen demonstration, compiled and executed on Apple Silicon. Terminal transcript rendered as PNG.*


## Build

```sh
git clone https://github.com/riceset/libft.git
cd libft
make
```

This creates `libft.a`. To include linked-list routines, build with `make bonus`; use `make fclean` before rebuilding when changing variants.

## Example: splitting a string

```c
#include <stdio.h>
#include <stdlib.h>
#include "libft.h"

int main(void)
{
    char **words = ft_split("C,Swift,Unix", ',');
    if (!words)
        return 1;
    for (int i = 0; words[i]; ++i)
    {
        printf("[%d] %s (length: %zu)\n", i, words[i], ft_strlen(words[i]));
        free(words[i]);
    }
    free(words);
    return 0;
}
```

Save as `demo.c` in the repository root:

```sh
cc -Wall -Wextra -Werror -I includes demo.c libft.a -o demo
./demo
```

Actual output (built and executed on macOS ARM64):

```text
[0] C (length: 1)
[1] Swift (length: 5)
[2] Unix (length: 4)
```

Each allocated word and the array are freed after use.

## Library surface

| Category | Examples |
| --- | --- |
| Character handling | `ft_isalpha`, `ft_isdigit`, `ft_toupper` |
| Strings | `ft_strlen`, `ft_split`, `ft_strjoin`, `ft_substr`, `ft_strtrim` |
| Memory | `ft_memset`, `ft_memcpy`, `ft_memmove`, `ft_calloc` |
| Conversion | `ft_atoi`, `ft_itoa`, `ft_atoi_base` |
| File descriptors | `ft_putchar_fd`, `ft_putstr_fd`, `ft_putnbr_fd` |
| Linked lists (bonus) | `ft_lstnew`, `ft_lstadd_back`, `ft_lstmap`, `ft_lstclear` |

The complete API is declared in [includes/libft.h](includes/libft.h). The project also contains additional utility functions beyond the original assignment's required set.
