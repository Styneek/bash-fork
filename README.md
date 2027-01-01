# Processes and Named Pipes

Three small operating systems exercises in C and Bash. They show how separate processes exchange data through named pipes (FIFOs).

**Stack:** C (POSIX), Bash

- `fifo_logger.sh`: a background process reads messages from a pipe and prints them as a log
- `fifo_sum.c`: creates N child processes; each sends a random number, and the parent adds them up
- `ping_pong.c`: a parent and a child exchange `PING` and `PONG` over two pipes

## Run it

Works on Linux and macOS.

```bash
git clone https://github.com/Styneek/bash-fork.git
cd bash-fork

bash fifo_logger.sh
gcc fifo_sum.c -o sum.out && ./sum.out 5     # the number of processes is required
gcc ping_pong.c -o ping.out && ./ping.out
```
