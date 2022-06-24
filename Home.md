Welcome to the gnv-bash wiki!

# Notes on working around the lack of fork()

* `nojobs.c` has `pid_t make_child (char *command, int flags)`, which I've #ifdef'd out for VMS, because it calls fork() and then returns, something that's not compatible with vfork(), so I'm going to have to patch all of its callers (5 in `execute_cmd.c` and one in `subst.c`) to not call `make_child()`.
* I've removed the previous VMS "fake fork" hack, which saved/restored the bash state for subshells, rather than calling fork(). Instead, for compatibility and memory isolation, I'm going to vfork()/execve() the subshell and then make sure the environment is set up in the subshell in the same way as it would've been through the current method of doing all the setup work in `execute_in_subshell()` and then jumping back to main() via `setjmp_nosigs (top_level);`.
