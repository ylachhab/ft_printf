# Ft_printf

A C implementation of a subset of `printf`, built as a static library.
It handles characters, strings, pointers, signed and unsigned decimal
values, hexadecimal values and literal percent signs.

```sh
make
cc -I. example.c libftprintf.a -o example
```

Include [`ft_printf.h`](ft_printf.h) in the caller. Try
`ft_printf("value=%d hex=%x\n", 42, 42)`. The formatter dispatches each
specifier to a conversion helper and returns the number of characters
written.
