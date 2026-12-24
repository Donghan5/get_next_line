# get_next_line

A C function that returns the next line from a file descriptor each time it is called. 42 project.

Score: **125/100**

```c
char	*get_next_line(int fd);
```

It returns the line including its `\n` if there is one, or `NULL` at the end of the file or on error. The caller must free the returned string.

## Usage

```c
#include "get_next_line.h"

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("README.md", O_RDONLY);
	line = get_next_line(fd);
	while (line)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

There is no Makefile. Compile the two source files with your own code:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c -o demo
```

`BUFFER_SIZE` is the number of bytes requested by each `read` call. It defaults to 42.

## How it works

The function reads blocks of `BUFFER_SIZE` bytes until it finds a newline, returns the first line, and keeps the rest for the next call. The remainder is stored in a static array indexed by file descriptor, so several files can be read in turn without losing their position.

The `_bonus` files contain the version submitted for the bonus part. The mandatory version also supports several file descriptors.

## Limitations

- Lines are handled as C strings, so files containing null bytes are not read correctly.
- If `read` fails after part of a line has been read, that part is discarded.
