# Easy Usage

Prepare your text file (see [example](example) for its format), and let it be `./text`.
At first `./alice` will read a file specified in cmdline option, or from stdin.

```bash
   ./alice ./test
# or
   ./alice < ./text
```

After `./alice` finished or stopped by `SIGINT`,
`./alice` outputs all learned patterns (`book`) and not-yet-learned text (`pool`).

# options

```
   ./alice --help
Usage: alice [options] [file]
  if file not specified, stdin will be read
options:
  -d, --delimiter            delimiter character between word and POS in text
  -l, --limit                preserved option
  -P, --pool-size            maximum pool size (= 20)
  -B, --book-size            maximum size of a book (= 5)
  -L, --log <filename=>      output logfile
  -I  <int>                  only when (time < I) or (T - time < I) (= T)
  -D, --debug                debug mode
  -?, --help                 it is this
```

## `-d, --delimiter`

入力テキストの 単語/POS の区切り文字を指定します.
デフォルトでは _ です.
  -P, --pool-size            maximum pool size (= 20)
  -B, --book-size            maximum size of a book (= 5)
  -L, --log <filename=>      output logfile
  -I  <int>                  only when (time < I) or (T - time < I) (= T)