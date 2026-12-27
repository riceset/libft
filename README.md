<h1 align="center">libft</h1>

<p align="center"><b><i>A reusable C utility library developed during the 42 curriculum.</i></b></p>

## Build

```sh
git clone https://github.com/riceset/libft.git
cd libft
make
```

This creates `libft.a`. To include linked-list routines, build with `make bonus`; use `make fclean` before rebuilding when changing variants.

## Use in your project

```c
#include "libft.h"

int main(void)
{
    ft_putstr_fd("Hello, world!\n", 1);
    return (0);
}
```

```sh
cc main.c libft.a -I includes -o main
./main
```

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
