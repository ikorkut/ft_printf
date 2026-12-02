# ft_printf

A re-implementation of the C standard library `printf()` function, built for the 42 curriculum and compiled as a static library (`libftprintf.a`).

## Supported conversions

| Specifier | Output |
|-----------|--------|
| `%c` | Single character |
| `%s` | String |
| `%p` | Pointer address in hexadecimal |
| `%d` `%i` | Signed decimal integer |
| `%u` | Unsigned decimal integer |
| `%x` `%X` | Hexadecimal (lowercase / uppercase) |
| `%%` | Percent sign |

Returns the number of characters printed, like the original.

## Usage

```bash
make
cc main.c libftprintf.a
```

## What I learned

Variadic functions (`stdarg.h`), number base conversion and building reusable static libraries.
