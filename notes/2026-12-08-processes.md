1. What happens, in terms of fork and exec, when you type ls in bash?
2. What's the difference between S and D state? Which one can't you kill, and why?
3. A server has 300 zombie processes. How do you get rid of them? Is killing the zombies themselves the answer?
4. Why send SIGTERM before SIGKILL? Give a real example from a production system.
5. What did kill -STOP do in the lab, and which state letter did ps show?


What i answered:

1. bash will creates a copy of itself and that copy will become its child, the child will execs the ls, it replace itself with ls
2. S is sleep and D is uninterrupted Sleep. Sleep can be woken up and killed D can't killed even with kill -9
3. To rid of them we have to kill the Parent process. Or can use SIGCHLD
4. SIGTERM asks the process to shutdown politely. we can collect it. SIGKILL terminates the process immediately. If we do sigkill in a database it will interupt the process in without andy exitcode and it will not save anything.
5. it is used to pause the process, the letter is T



Correct answer:

Score: 18 out of 25, up from 13 yesterday. You understand the main ideas now. What's missing is the "why" behind them, and interviewers always ask for that.

1. fork and exec: 4/5. Correct. What's missing is the last step: the parent bash waits, then collects ls's exit code. That's what $? shows.

2. S vs D: 3/5. You have the "can't kill" part right, but not why:

S is waiting for an event, such as keyboard input, a timer or network data.
D is waiting inside the kernel on I/O, usually a disk or NFS mount. Signals are only handled once that I/O returns, so even -9 has to wait.
D processes count toward load average. That's why a dead NFS mount shows load 40 with an idle CPU. Remember that link for Wednesday's load-average lesson.

3. 300 zombies: 3/5. Killing the parent is right. When the parent dies, the zombies are passed to PID 1, which collects their exit codes and clears them. On SIGCHLD:

Sending SIGCHLD to the parent only helps if the parent's code actually collects its children's exit codes when it gets that signal. Often a buggy parent doesn't, so this isn't reliable.
The point interviewers look for: a zombie can't be killed, because it's already dead. The real fix is the bug in the parent's code.
Zombies use no CPU or memory. The risk is running out of PIDs.

4. SIGTERM before SIGKILL: 3/5.

On SIGTERM, the process catches the signal and cleans up: it flushes buffers, closes connections, finishes or rolls back transactions, and removes its lock and PID files.
"Won't save anything" isn't accurate for a database. Committed data is protected by the write-ahead log. With SIGKILL, in-flight transactions are lost and the next start runs crash recovery, which can take a long time. Stale PID or lock files can also stop the service from starting at all.

5. kill -STOP: 5/5. Correct: it pauses the process, ps shows T, and SIGCONT resumes it. As a bonus fact, SIGSTOP can't be caught or ignored.
