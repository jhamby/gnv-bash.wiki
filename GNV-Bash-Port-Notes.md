Welcome to the gnv-bash wiki!

# Notes on working around the lack of fork()

* `nojobs.c` has `pid_t make_child (char *command, int flags)`, which I've #ifdef'd out for VMS, because it calls fork() and then returns, something that's not compatible with vfork(), so I'm going to have to patch all of its callers (5 in `execute_cmd.c` and one in `subst.c`) to not call `make_child()`.
* I've removed the previous VMS "fake fork" hack, which saved/restored the bash state for subshells, rather than calling fork(). Instead, for compatibility and memory isolation, I'm going to vfork()/execve() the subshell and then make sure the environment is set up in the subshell in the same way as it would've been through the current method of doing all the setup work in `execute_in_subshell()` and then jumping back to main() via `setjmp_nosigs (top_level);`.
* `make_child(cmd, flags)` logic (no job control):
    * `if (command) free (command);`
    * `start_pipeline()` - sets `already_making_children` to 1 (tested in execute_cmd.c).
    * possibly call `sync_buffered_stream(default_buffered_input);`
    * `if (interactive_shell)` then block SIGTERM, saving the old mask, and call `set_signal_handler (SIGTERM, SIG_DFL);`
    * call `fork()`, then in parent, call `set_signal_handler (SIGTERM, SIG_IGN);` and `sigprocmask` to the old mask
    * if the parent got an error forking, throw to top level.
    * in the child, `unset_bash_input (0);`, `CLRINTERRUPT;`, `restore_sigmask()`, `subshell_environment |= SUBSHELL_IGNTRAP;`, `default_tty_job_signals ();`
    * in the parent, `last_made_pid = pid;`, `if (async_p) last_asynchronous_pid = pid;`, `add_pid (pid, async_p);`
    * `return (pid);`
* Tracing through `main()` to see how best to execve() the shell as a subshell:
    * `void check_dev_tty()` doesn't appear to do anything useful? It was added in bash 2.00, but I don't see what the purpose of it is, since it doesn't have any side effects or return any values. I'm going to `#ifdef` it out for `__VMS`.
* Subshell implementation strategy:
    * create `vfork_subshell.c/h`, based on `vms_fakefork.c/h`, except that it implements functions and a struct to serialize the process state (global variables, local and exported shell variables, aliases, and functions) and then send it to the subshell by writing the flattened state to a pipe whose file descriptor is passed as a command-line argument to the subshell. When the subshell parses `argv[]` and sees `--ssfd n`, it reads the global state from file descriptor `n` and then executes the subshell logic (parsing and executing a string or file), before exiting with the result status (same as UNIX).
    * We can take advantage of bash's behavior of calling setjmp() to set a top-level fallback, to analyze and verify that the subshell can't "throw" any higher than the state that we pass into it.
    * I'm going to re-enable `make_child()` in `nojobs.c` but modify it for `#ifdef VFORK_SUBSHELL` (defined in `config_vms.h` but could be added as a configure option) to create a new pipe to communicate with the child bash, `vfork()`, call `execve()` in the child with `--ssfd n` as the arguments (subshell file descriptor to read from), then return in the parent to follow the parent code path as normal.
    * For the child code path, I'm going to add an `#ifdef VFORK_SUBSHELL` section as close to the top of `main()` as possible to look for the `--ssfd` option as `argv[1]` and the file descriptor to read the state from as `argv[2]`. From there, after calling `setlocale()` and any other initialization of the C runtime library not already handled, I'm going to jump to as few individual code paths as necessary to handle all of the cases where `make_child()` is called.

## Calls to make_child

* execute_command_internal( COMMAND *command, int async, int pipe_in, int pipe_out, struct fd_bitmap *fds_to_close )
    * for the `cm_subshell` and want/force/require subshell cases, `make_child()` is called with either `FORK_ASYNC` or `0`. The child code path collapses to `execute_in_subshell(command, async, pipe_in, pipe_out, fds_to_close)`

* execute_coproc( COMMAND *command, int pipe_in, int pipe_out, struct fd_bitmap *fds_to_close )
    * same deal: turns into a call to `execute_in_subshell(command, 1, wpipe[0], rpipe[1], fds_to_close)`. In both of these cases, the child shouldn't have to close any fds if the `fcntl()` call to set `FD_CLOEXEC` before calling `execve` does its job.

* execute_null_command( REDIRECT *redirects, int pipe_in, int pipe_out, int async )
    * if async is set or fork is forced, the child will set `interactive` and `subshell_environment` appropriately, then call `do_redirections(redirects, RX_ACTIVE)` and exit with success or failure.