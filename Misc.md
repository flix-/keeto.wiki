# Debug running process
1. Put POX509_DEBUG where program shall start sleeping
2. gdb -p <process_id>
3. show frames with bt
4. selet frame with frame #
5. set breakpoint
6. set sleepy = 0
7. continue

# Questions
1. A function that malloc a buffer for the caller. If the function fails and returns an error code. Shall the buffer be freed by the caller or the callee?