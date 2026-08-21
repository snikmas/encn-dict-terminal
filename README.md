# English-Chinese dictionary for the terminal

A C and ncurses application that translates English and Chinese words through
the Youdao translation API. It supports both directions and keeps the current
translation history and saved words in memory while the program runs.

## Features

- Translate English to Chinese.
- Translate Chinese to English.
- Navigate the application with an ncurses interface.
- Save translations for the current session.
- Review the current session's translation history.
- Clear saved words or history from the menu.

## Install the dependencies

The project builds on Ubuntu or WSL with these packages:

- `gcc` (C compiler)
- `make`
- `curl` (`libcurl4-openssl-dev`)
- `openssl` (`libssl-dev`)
- `uuid` (`uuid-dev`)
- `ncurses` (`libncurses5-dev`, `libncursesw5-dev`)

On Ubuntu/WSL, install them with:

```bash
sudo apt update
sudo apt install build-essential \
                 libcurl4-openssl-dev \
                 libssl-dev \
                 uuid-dev \
                 libncurses5-dev \
                 libncursesw5-dev
```

## Configure, build, and run

The public checkout does not include `finished/headers/config.h`, but
`finished/headers/main.h` includes it. Create that header locally with the
required Youdao credentials before you build. Keep the header untracked and do
not commit the credentials.

The Makefile is in `finished/`, so run the build from that directory:

```bash
git clone https://github.com/snikmas/encn-dict-terminal.git
cd encn-dict-terminal
cd finished
make
./bin/main
```

Use the menu to choose a translation direction, save a result, review saved
words, review history, or exit.

The client sends signed requests to Youdao's translation API. The project does
not yet provide a documented environment-variable configuration for these
values.

## Current limits

- Saved words and history are kept in memory and disappear when the program exits.
- The program does not provide a persistent local database or export format.
- The current input handling does not promise support for long phrases or every
  multi-word input.

## Clean the build

Run this command from `finished/`:

```bash
make clean
```
