# ft_printf

A reimplementation of the C standard library `printf`, built as part of the 42 curriculum at 1337. The project focuses on variadic functions and number formatting.

## Supported conversions

| Specifier | Output |
| --- | --- |
| `%c` | Character |
| `%s` | String |
| `%d` `%i` | Signed integer |
| `%u` | Unsigned integer |
| `%x` `%X` | Hexadecimal, lowercase or uppercase |
| `%p` | Pointer address |
| `%%` | Percent sign |

Flags, width and precision are not supported.

## Build

Requires macOS (the header includes `libc.h`), a C compiler and `make`.

```sh
make          # builds libftprintf.a
```

## Usage

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hello %s, you are number %d\n", "world", 42);
    return (0);
}
```

```sh
cc main.c libftprintf.a -o demo && ./demo
```
