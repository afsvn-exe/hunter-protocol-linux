# HUNTER PROTOCOL 2.0 — LINUX SYSTEMS FORGE

**84 Sessions | 14 Weeks | 4 Phases | 1 Transformation**

```
DESIGN PRINCIPLE:
You never study C in the abstract. You build Linux tools from Day 1.
Every C concept arrives the moment you need it — not a week early in
isolation. Seacord's discipline is enforced on every line from the start.
The language is learned because the system demands it.

OLD: Learn C (Weeks 1-4) → Apply C to Linux (Weeks 5-14)
NEW: Build Linux tools from Day 1 → Learn C because you need it
```

```
FROM: "I use Linux. I know some commands. I can write C."
TO:   "I understand what the kernel does when I call open().
       I know what fork() copies and what it shares. I can
       trace any program from main() to syscall to scheduler
       and back. I write C the way Seacord intended — correct,
       portable, and defensible. Hand me any POSIX system and
       I'll build on it. Hand me any closed system and I'll
       make the black box transparent."
```

---

## Tracking

```
Current Streak: [ ]     Total Deaths: ☠ [ ]     Current Phase: [ ]
Start Date: 2026-02-19  Target End: 2026-05-29   Current Day: [ ]
```

---

## Repository Structure

```
hunter-protocol-linux/
├── tools/                 ← Standalone tools built throughout curriculum
│   ├── hcat/              ← Day 1: cat clone (first program)
│   ├── hwc/               ← Day 3: wc clone
│   ├── hxxd/              ← Day 4: hex dumper
│   ├── hhead/             ← Day 5: head/tail clone
│   ├── hcp/               ← Day 7: cp clone
│   ├── hstat/             ← Day 8: stat display
│   ├── hfind/             ← Day 11: find clone
│   ├── hgrep/             ← Phase 1 Boss: grep clone
│   ├── netcat-lite/       ← Week 12: minimal netcat clone
│   └── watchd/            ← Week 13: file system watcher daemon
├── libs/                  ← Libraries extracted from building tools
│   ├── cforge/            ← Grows organically: error handling, safe math, types
│   ├── strbuf/            ← Week 3: needed for grep, extracted into library
│   ├── spawner/           ← Week 5: process launcher
│   ├── memvis/            ← Week 6: memory visualizer
│   ├── sigwatch/          ← Week 7: signal framework
│   ├── pipeline/          ← Week 8: pipeline executor
│   ├── threadpool/        ← Weeks 9-10: thread pool
│   └── ipcbench/          ← Week 11: IPC benchmarks
├── capstone/
│   └── taskmaster/        ← Week 14: process supervisor
├── bosses/                ← Phase boss integrations
│   ├── grep-clone/        ← Phase 1: cforge+strbuf+file I/O
│   ├── procmon/           ← Phase 2: spawner+memvis+sigwatch
│   └── logagg/            ← Phase 3: multi-process log aggregator
├── docs/
│   ├── DEATH_LOG.md
│   ├── GAP_LIST.md
│   └── sessions/          ← Daily session notes (student-written)
└── README.md
```

---

## How C Concepts Arrive

C is never studied in isolation. Every concept enters through a Linux building task:

```
LINUX TASK                          C CONCEPT THAT ARRIVES
──────────────────────────          ─────────────────────────────────
Build cat clone (Day 1)         →   Compilation, main(), read/write,
                                    ssize_t vs int, error checking
Build echo clone (Day 2)        →   argc/argv, string basics, stdout
Build wc clone (Day 3)          →   Buffered I/O loop, counting types,
                                    size_t for sizes, EOF handling
Build hex dumper (Day 4)        →   unsigned char, printf formats,
                                    arrays, pointer arithmetic
Build head/tail (Day 5)         →   lseek, strtol (safe conversion),
                                    getopt for command-line parsing
Build cp clone (Day 7)          →   open() flags, mode_t, the copy
                                    loop, partial write handling
Build stat display (Day 8)      →   Structs (struct stat), macros,
                                    typedef, time formatting
Build find clone (Day 11)       →   Recursion, opendir/readdir,
                                    struct dirent, path strings
Need dynamic strings (Day 13)   →   malloc, free, sizeof, heap vs stack
Need string growth (Day 14)     →   realloc, geometric growth, size_t
Need string search (Day 15)     →   memcpy, memmove, string.h
Need multi-resource cleanup     →   goto-based cleanup pattern
  (Day 19)
Need portable code (Day 21)     →   Preprocessor, #ifdef, _Static_assert
Need to trace bugs (Day 22)     →   GDB, ASan, UBSan, Valgrind
```

**The rule:** Sensei never says "today we study pointers." Sensei says "today we build a stat display tool — and here's why that struct needs to be accessed this way."

---

## Compiler Flags (Permanent — From Day 1)

```makefile
CC       = gcc
CFLAGS   = -std=c17 -Wall -Wextra -Werror -pedantic -Wconversion -Wshadow \
           -Wstrict-prototypes -fstack-protector-strong
SANFLAGS = -fsanitize=address,undefined -fno-omit-frame-pointer
DBGFLAGS = -g3 -O0
```

These flags are non-negotiable from the first compilation. They ARE the teacher — the compiler catches mistakes before the sensei does.

---

## Primary Texts (Sensei Reference)

| Text | Role | How It's Used |
|------|------|---------------|
| *Effective C, 2nd Ed.* — Seacord | Language discipline | Sensei enforces Seacord's rules on every line. Student never reads chapters in isolation. |
| *System Programming in Linux* — Weiss | Kernel interface | Sensei synthesizes relevant sections into BUILD context. |
| `man` pages | Authoritative reference | Student reads these directly. Primary documentation habit. |

---

# THE 84-DAY ROADMAP

## PHASE 1 — THE INITIATE: Build First, Learn C Through Building (Weeks 1–4)

> *"You don't learn to swim by studying water. You get in the pool. Today you build your first Linux tool. Tomorrow you build another. The C you need will arrive exactly when you need it — and not one moment sooner."*

**Scaffolding: HEAVY** — Full function signatures, detailed TODOs, compiler doing half the teaching.

---

### WEEK 1 — First Blood: Command-Line Tools

**What you build:** 5 working Linux command-line tools from scratch
**What you learn (because you needed it):** Compilation, types, I/O, error handling, strace
**cforge grows:** Error utilities (die(), die_errno()) extracted by end of week
**Source material (sensei reference):** EC Ch1-3, Ch8 | WS Ch1-2, Ch4

| Day | Done | You Build | C Concepts That Arrive (just-in-time) | Miniboss Defeat Condition |
|-----|------|-----------|---------------------------------------|---------------------------|
| 1 | [ ] | **hcat — a cat clone.** Read files, write to stdout. Handle multiple file arguments. Handle - for stdin. Your first Makefile. | Compilation pipeline (gcc -o), main(argc, argv), open()/read()/write()/close(), checking return values, ssize_t not int, errno/perror. **Seacord enforced:** correct types from first line. | hcat reads files and stdin. Handles missing files with error message (no crash). strace hcat /etc/hostname understood. Makefile builds with all warning flags. |
| 2 | [ ] | **hecho — an echo clone.** Print arguments with options: -n (no newline), -e (escape sequences like \t, \n). | argc/argv traversal, string literals vs char *, write() vs printf(), for loop idioms, character comparison. **Seacord enforced:** const char * for strings you don't modify. | hecho -n hello world matches /bin/echo -n hello world. Basic escape handling works. |
| 3 | [ ] | **hwc — a wc clone.** Count lines, words, bytes. Handle multiple files. Handle stdin. Print totals. | Buffered I/O loop pattern (read into buffer, scan buffer), size_t for counts (not int — files can exceed 2GB), state machine for word counting, STDIN_FILENO. **Seacord enforced:** no integer truncation. | hwc output matches wc for text files, binary files, and stdin pipe. Counts correct on files > 4GB. |
| 4 | [ ] | **hxxd — a hex dumper.** Display file contents in hex + ASCII (like xxd). 16 bytes per line. Offset column. Printable vs non-printable characters. | unsigned char (bytes are unsigned), printf format specifiers (%02x, %08x), arrays, pointer arithmetic basics, isprint(). **Seacord enforced:** use unsigned char for raw byte data. | hxxd /bin/ls \| head produces clean hex dump. Non-printable chars show as dot. Offset column correct. |
| 5 | [ ] | **hhead — head/tail clone.** Print first N or last N lines of a file. -n option. Default 10 lines. | getopt() for option parsing, strtol() for safe string-to-integer (not atoi), lseek() for tail implementation, off_t type. **Seacord enforced:** safe integer conversion, no atoi ever. | hhead -n 5 file and hhead -t -n 5 file (tail mode) match head/tail output. Handles empty files, files shorter than N lines. |
| 6 | [ ] | **BOSS DAY — Extract cforge v0.1.** Review all 5 tools. Identify repeated patterns. Extract die(), die_errno(), xmalloc(), safe integer conversion into cforge/ library. Refactor all tools to use it. | Separate compilation (multiple .c files), header file design (#include mechanics, include guards), static vs extern linkage, library Makefile. **Seacord enforced:** proper header hygiene, no function leaks. | cforge library compiles independently. All 5 tools refactored to use it. nm shows clean symbol table. All tools still pass tests. ASan clean on everything. |

**Rest Day — Week 1 Retrospective**

---

### WEEK 2 — The File System: Deeper Tools, Deeper C

**What you build:** File manipulation tools that require understanding the kernel's fd/inode model
**What you learn (because you needed it):** Structs, the three-table fd model, file metadata, directory traversal
**cforge grows:** Platform detection, safe math added
**Source material:** EC Ch2, Ch4-5, Ch9 | WS Ch4-6

| Day | Done | You Build | C Concepts That Arrive (just-in-time) | Miniboss Defeat Condition |
|-----|------|-----------|---------------------------------------|---------------------------|
| 7 | [ ] | **hcp — a cp clone.** Copy files with proper permissions. Handle overwrite protection. Configurable buffer size. Time it with different buffer sizes. | open() flags deep dive (O_CREAT, O_TRUNC, O_EXCL, O_WRONLY), mode_t, umask(), the copy loop with partial write handling, buffer size and performance (strace to count syscalls). The **three-table fd model** arrives here — draw it. | hcp src dst preserves permissions. strace shows correct syscall sequence. Buffer size experiment logged (1B vs 4KB vs 64KB). |
| 8 | [ ] | **hstat — a stat display tool.** Pretty-print file metadata like the stat command. Permissions string, timestamps, size, links, inode number. Symlink handling with lstat. | struct stat (your first complex struct), accessing struct members, S_ISREG/S_ISDIR/S_ISLNK macros, typedef, time_t and ctime(), lstat() vs stat() vs fstat(). **Seacord enforced:** understand struct layout, padding. | hstat /etc/passwd shows all metadata correctly. hstat /tmp shows directory. Symlinks detected and resolved. Permission string matches ls -l. |
| 9 | [ ] | **htouch + hrm — file creation and removal.** Create files, update timestamps. Remove files with confirmation prompt for write-protected files. | creat() vs open() with O_CREAT, unlink() vs remove(), access() for permission checks, interactive I/O (fgets for user input). umask interaction with creation mode. | htouch newfile creates with 0666 & ~umask. hrm file prompts for write-protected files. Both handle errors (EACCES, ENOENT) gracefully. |
| 10 | [ ] | **hchmod — permission changer.** Parse octal and symbolic modes. Apply to files. Recursive option for directories. | Bitwise operations (\|, &, ~, <<), octal literals, parsing strings to build mode bits, chmod() syscall. **Seacord enforced:** understand unsigned types for bit manipulation. | hchmod 755 file and hchmod u+x file both work. Recursive mode changes all entries in a directory tree. |
| 11 | [ ] | **hfind — a simple find clone.** Recursive directory traversal. Filter by name pattern, type (-f/-d), size. Print matching paths. | opendir()/readdir()/closedir(), struct dirent, recursion, string pattern matching (basic glob), path construction (string concatenation challenges motivate Week 3's strbuf). | hfind /etc -name "*.conf" finds config files. -type f filters to regular files. No crashes on permission denied (skip and report). Handles deep nesting. |
| 12 | [ ] | **BOSS DAY — File toolkit integration + cforge v0.2.** Review all file tools. Extract common patterns. Add platform.h (compile-time assertions for type sizes, endianness detection). Add safe math (overflow-checked arithmetic). Refactor. | Preprocessor deep dive: #ifdef, #ifndef, _Static_assert, __FILE__/__LINE__, conditional compilation. __builtin_add_overflow for safe arithmetic. **Seacord enforced:** compile-time guarantees on all platform assumptions. | cforge v0.2: error module + platform module + safe math module. All tools refactored. _Static_assert verifies type sizes at compile time. All tools ASan/UBSan clean. |

**Rest Day — Week 2 Retrospective**

---

### WEEK 3 — Dynamic Memory: strbuf (Because grep Demands It)

**What you build:** strbuf — a dynamic string library. Motivated by hfind's painful path concatenation and hgrep's need for dynamic line reading.
**What you learn (because you needed it):** Heap allocation, ownership, realloc, memory lifecycle
**cforge grows:** xmalloc/xrealloc wrappers
**Source material:** EC Ch6-7 | WS Ch2

| Day | Done | You Build | C Concepts That Arrive (just-in-time) | Miniboss Defeat Condition |
|-----|------|-----------|---------------------------------------|---------------------------|
| 13 | [ ] | **strbuf_create / strbuf_destroy.** Design the struct. Initial allocation. Clean destruction. | malloc(), free(), sizeof, heap vs stack memory, dangling pointers, memory states (uninitialized, assigned, freed). **Draw the memory layout.** Valgrind introduced here. | Struct designed. Create/destroy cycle has zero leaks under Valgrind. Memory state diagram drawn and understood. |
| 14 | [ ] | **strbuf_append / strbuf_ensure_cap.** Geometric growth strategy. The realloc trap (old pointer invalidated). | realloc() semantics (returns NEW pointer), reallocarray() for safe size multiplication, amortized O(1) analysis, size_t for all sizes. **Seacord enforced:** never use old pointer after realloc. Document ownership. | Append 100K characters one at a time — still O(n) total. Realloc failure handled (doesn't leak original buffer). Ownership documented in header. |
| 15 | [ ] | **String operations.** strbuf_append_str, strbuf_insert, strbuf_delete, strbuf_find. | strlen(), memcpy(), memmove() (overlapping regions), strstr(), NUL terminator discipline. Why strcpy is dangerous. **Seacord enforced:** bounds-check every operation. | Insert at position 0, middle, end all work. Delete handles boundary positions. Find returns correct index. All bounds-checked — adversarial positions tested. |
| 16 | [ ] | **strbuf_split / strbuf_join.** Split string by delimiter, return array. Join array of strbufs. | Arrays of pointers (strbuf **), allocating arrays of structs, memory ownership for returned arrays (who frees what?), const correctness. | Split "a:b:c" by ':' returns 3 strbufs. Join reverses it. Memory ownership clearly documented. Valgrind clean. |
| 17 | [ ] | **strbuf_read_line / strbuf_read_file.** Read a line from fd. Read entire file into strbuf. Handle arbitrary-length lines. Handle binary data. | Buffered reading into dynamic buffer, '\n' scanning, growing buffer on long lines, embedded NUL bytes in binary data (length vs NUL-termination). | Reads a 10MB single-line file without issue. Reads binary files without corruption. No buffer overflow on any input. |
| 18 | [ ] | **BOSS DAY — strbuf complete.** Full library. Refactor hfind to use strbuf for path building. Write comprehensive tests. | Test harness design. Boundary testing. Memory leak testing methodology. **Adversarial test:** strbuf_append with SIZE_MAX. strbuf_insert at every boundary. | strbuf complete: all functions tested, Valgrind clean, ASan/UBSan clean. hfind refactored to use strbuf. Feynman explanation of ownership model. |

**Rest Day — Week 3 Retrospective**

---

### WEEK 4 — Hardening, Debugging & Phase Boss

**What you build:** hgrep (grep clone using everything) + hardening of all previous code
**What you learn (because you needed it):** Debugging, cleanup patterns, const correctness, code review
**cforge grows:** Final v1.0
**Source material:** EC Ch5, Ch10-11 | WS Ch2

| Day | Done | You Build | C Concepts That Arrive (just-in-time) | Miniboss Defeat Condition |
|-----|------|-----------|---------------------------------------|---------------------------|
| 19 | [ ] | **hgrep v1 — basic grep.** Search for pattern in files. Print matching lines with line numbers. Handle multiple files. Use strbuf for line reading. Use cforge for errors. | Integration: combining libraries. Function pointers (for extensible matching). **The goto cleanup pattern** — hgrep opens files and allocates memory; every error path must clean up both. | hgrep pattern file1 file2 shows matches with filenames and line numbers. Handles missing files gracefully (report and continue). |
| 20 | [ ] | **hgrep v2 — robustness.** Binary file detection. Large file handling (no full-memory load). Recursive directory search (-r). Multiple pattern support. | Multi-resource cleanup with goto. Error handling strategy: fail on allocation errors, skip on file access errors. switch discipline (always default). | hgrep -r pattern /etc searches recursively. Binary files detected and skipped. /dev/zero doesn't hang. |
| 21 | [ ] | **Debugging deep dive.** Run ALL previous tools under GDB. Run ALL under ASan/UBSan. Fix every finding. | GDB: break, run, print, backtrace, watch, info locals. ASan: buffer overflow, use-after-free detection. UBSan: signed overflow, null pointer, shift. | Every tool runs clean under ASan + UBSan. Can trace through strbuf_append in GDB. GDB is no longer scary. |
| 22 | [ ] | **Const correctness retrofit.** Add const everywhere it belongs across all code. Document ownership in every header. | const char * vs char * const vs const char * const. restrict qualifier. Why const matters for API contracts. Ownership documentation patterns. | Every function has correct const qualifiers. Every header documents who owns returned memory. |
| 23 | [ ] | **Code review & style ranking.** Sensei reviews all code. Style rank assigned. Refactor weakest code to B-rank minimum. | Program structure: coupling/cohesion, module boundaries, static for internal functions. nm to verify no symbol leaks. | All code reviewed. Worst refactored to B-rank. nm shows clean boundaries. static on all internal functions. |
| 24 | [ ] | **PHASE BOSS — hgrep final.** Polish grep clone: recursive, binary-safe, multi-file, adversarially tested (/dev/zero, enormous lines, permission-denied directories). | Everything from Phase 1 converges. Feynman explanation from main() through every syscall to kernel and back. | hgrep complete: recursive, binary-safe, all edge cases, ASan/UBSan/Valgrind clean. **Phase 1 complete.** |

**Rest Day — Week 4 Retrospective + Phase Transition**

---

## PHASE 2 — THE HUNTER: Processes & Memory (Weeks 5–7)

> *"Every tool you've built is a process. You've been living inside one without understanding it. Now you meet the process — Linux's unit of life."*

**Scaffolding: MEDIUM** — Function signatures provided, minimal TODOs.

---

### WEEK 5 — Process Lifecycle

**Deliverable:** spawner (process launcher with job control)
**Source material:** WS Ch10-11

| Day | Done | You Build | C/Linux Concepts That Arrive | Miniboss Defeat Condition |
|-----|------|-----------|------------------------------|---------------------------|
| 25 | [ ] | **Process explorer.** Walk process tree via /proc. Print PID, PPID, command for ancestors up to PID 1. | Process fundamentals: PID, PPID, process groups, sessions. /proc as kernel window. pid_t type. | ancestors prints tree from self to PID 1. /proc fields understood. |
| 26 | [ ] | **ELF inspector.** Print addresses of variables in text, data, BSS, heap, stack. Compare with /proc/self/maps. | ELF segments, virtual memory layout. readelf and objdump. Address spaces. | Output matches /proc/self/maps regions. Can predict segment for any variable. |
| 27 | [ ] | **fork() experiments.** Explore shared fd offsets, COW behavior, variable independence. strace -f to see clone(). | fork() return values, what gets copied (memory via COW, fd table), what gets shared (open file descriptions). **Draw the state.** | Predict output of 3 fork scenarios before running. All 3 correct. strace -f output explained. |
| 28 | [ ] | **exec() and fork-exec pattern.** Build command executor. Handle exec failure (_exit, not return). | execve() and exec family. What exec replaces. _exit() vs exit() in child. O_CLOEXEC. | spawner_exec works. Failed exec handled. No fd leaks. O_CLOEXEC understood. |
| 29 | [ ] | **wait/waitpid and zombie prevention.** Launch 5 children, wait, report status. Verify zero zombies. | waitpid() status macros: WIFEXITED, WEXITSTATUS, WIFSIGNALED. Zombies. WNOHANG. | 5 children launched, reaped, status reported. ps shows zero zombies. |
| 30 | [ ] | **BOSS — spawner complete.** Process launcher: start, track, wait, report. No zombies. | Process groups (setpgid), foreground/background. Principal-agent pattern. | spawner complete: launch, track, report. Handles crash, signal, normal exit. ASan clean. |

**Rest Day — Week 5 Retrospective**

---

### WEEK 6 — Virtual Memory

**Deliverable:** memvis (memory layout visualizer)
**Source material:** WS Ch11, man mmap(2)

| Day | Done | You Build | C/Linux Concepts That Arrive | Miniboss Defeat Condition |
|-----|------|-----------|------------------------------|---------------------------|
| 31 | [ ] | **Page fault counter.** Touch memory patterns, count faults via /proc/self/stat. | Pages, page tables, TLB. Minor vs major faults. getpagesize(). | Predict fault counts for 3 patterns. 2/3 correct minimum. |
| 32 | [ ] | **mmap file reader.** Rewrite hcat with mmap. Build mmap-based file search. | mmap(): MAP_PRIVATE/SHARED, PROT flags, MAP_ANONYMOUS. munmap(). | mmap-cat works. Performance compared with read-cat. strace understood. |
| 33 | [ ] | **/proc/self/maps parser.** Parse address ranges, permissions, backing files. Categorize regions. | String parsing, hex address parsing (strtoul base 16). COW deep dive. | Clean table of all memory regions with labels. Every permission combination explained. |
| 34 | [ ] | **Allocation tracker.** malloc various sizes, strace to see brk vs mmap. Monitor process memory over time. | brk/sbrk vs mmap in glibc malloc. MMAP_THRESHOLD. /proc/pid/status memory fields. | Correctly predicts brk vs mmap per allocation. Memory stats sampled over time. |
| 35 | [ ] | **Cross-process memory viewer.** Takes PID, displays memory layout, RSS, faults, threads. Live updating. | /proc/<pid>/ access. Process descriptor overview. Context switches. | memvis <pid> shows live memory stats. Correctly shows RSS growth during allocation. |
| 36 | [ ] | **BOSS — memvis complete.** Self mode and PID mode. Maps parser, region labels, timeline. | Virtual memory is an abstraction layer. | memvis complete. Both modes working. Can explain virtual-to-physical translation. ASan clean. |

**Rest Day — Week 6 Retrospective**

---

### WEEK 7 — Signals & Error Architecture

**Deliverable:** sigwatch (signal monitor and handler framework)
**Source material:** WS Ch8-9

| Day | Done | You Build | C/Linux Concepts That Arrive | Miniboss Defeat Condition |
|-----|------|-----------|------------------------------|---------------------------|
| 37 | [ ] | **Signal catcher.** Register handlers for 5 signals. Send from another terminal. Log receipt. | Signal types, default dispositions, delivery lifecycle. signal() and why it's unreliable. | 5 signals caught and logged. |
| 38 | [ ] | **sigaction deep dive.** Rewrite with SA_SIGINFO. Compare with signal(). Block signals during handler. | struct sigaction, sa_mask, sa_flags. SA_RESTART, SA_SIGINFO. Why sigaction > signal. | Full signal info printed. Behavior difference documented. |
| 39 | [ ] | **Signal masks and pending.** Block SIGINT during work, unblock, verify delivery. Test queueing. | sigemptyset, sigaddset, sigprocmask. sigpending(). Standard vs real-time queueing. | Block/unblock demonstrated. Standard signal non-queueing explained. |
| 40 | [ ] | **Async-signal safety & self-pipe trick.** Signal handler writes to pipe, main loop reads via select/poll. | What you CANNOT do in handlers. sig_atomic_t. Self-pipe trick as mechanism design. | Self-pipe working. Handler minimal. Main loop processes safely. |
| 41 | [ ] | **POSIX timers.** Multi-timer system with real-time signals. Progress bar with timer. | timer_create, timer_settime. Real-time signals. CLOCK_MONOTONIC vs CLOCK_REALTIME. | 3 timers at different intervals. Correct dispatch. Cleanup on exit. |
| 42 | [ ] | **BOSS — sigwatch complete.** Registration API, event log, self-pipe, timers, graceful SIGTERM shutdown. | Full signal architecture. Signals are interrupts — self-pipe converts chaos to control. | sigwatch complete. Rapid signal delivery test passed. |

**Rest Day — Week 7 Retrospective**

### ⚔️ PHASE 2 BOSS — Process Monitor (procmon)

Combine spawner + memvis + sigwatch: launch child, monitor memory via /proc, handle SIGCHLD for termination, SIGINT for graceful shutdown, display real-time stats. Handle child crash, hang (timeout kill), Ctrl+C.

**Defeat condition:** Working. All sanitizers clean. Handles crash, hang, Ctrl+C. Feynman explanation. No fd leaks, no signal races.

---

## PHASE 3 — THE PREDATOR: Concurrency & IPC (Weeks 8–11)

> *"Shared state without discipline is a bomb with a random fuse."*

**Scaffolding: LIGHT** — Requirements in prose. Student designs everything.

---

### WEEK 8 — Pipes, FIFOs & Redirection

**Deliverable:** pipeline (shell pipeline executor)
**Source material:** WS Ch13

| Day | Done | You Build | C/Linux Concepts That Arrive | Miniboss Defeat Condition |
|-----|------|-----------|------------------------------|---------------------------|
| 43 | [ ] | **Pipe fundamentals.** Parent-child pipe. Handle EOF and SIGPIPE. | pipe(), read/write ends. PIPE_BUF. EOF on close. SIGPIPE. **Draw fd state.** | Pipe working. Partial reads handled. strace -f understood. |
| 44 | [ ] | **dup2 and I/O redirection.** Build ls \| wc -l with fork+pipe+dup2+exec. | dup(), dup2(). Redirecting pipe to stdout. Close-after-dup discipline. | Pipeline works. Zero fd leaks (verified /proc/self/fd). |
| 45 | [ ] | **Multi-stage pipelines.** 3-process chain. N-process generalization. | N-1 pipes for N processes. Close ALL unused ends in every process. | 3-stage works. Generalized to N. No hangs. |
| 46 | [ ] | **FIFOs and popen.** Named pipe messages. popen for command capture. | mkfifo(), FIFO semantics. popen/pclose. When to use which. | FIFO message system works. popen captures into strbuf. |
| 47 | [ ] | **Pipeline error handling.** Mid-pipeline death. SIGPIPE propagation. Exit status collection. | Mid-pipeline failure modes. SIGPIPE decisions. waitpid loop. | Handles mid-pipeline death. Reports which stage failed. No zombies. |
| 48 | [ ] | **BOSS — pipeline complete.** Parse and execute "cmd1 \| cmd2 \| cmd3". | Unix composition philosophy. | N-stage pipeline. Mid-failure handling. Zero fd leaks. Zero zombies. |

**Rest Day — Week 8 Retrospective**

---

### WEEK 9 — POSIX Threads, Part I

**Deliverable:** threadpool v1 (fixed workers, mutex+condvar queue)
**Source material:** WS Ch15-16

| Day | Done | You Build | C/Linux Concepts That Arrive | Miniboss Defeat Condition |
|-----|------|-----------|------------------------------|---------------------------|
| 49 | [ ] | **Thread basics.** 4 threads, pass data via struct, join all. strace clone(). | pthread_create/join/exit. Shared vs private memory. Thread argument passing. | 4 threads run and join. strace clone() identified. |
| 50 | [ ] | **The data race.** Shared counter without mutex (wrong), with TSan (reported), with mutex (correct). | Mutexes: init/lock/unlock/destroy. ERRORCHECK type. TSan as glass-box tool. | Without mutex: wrong. TSan: reported. With mutex: correct every time. |
| 51 | [ ] | **Thread-safe linked list.** Insert/remove from multiple threads. Fine-grained locking. | Critical sections. Lock scope. Mutex types. Deadlock and lock ordering. | Concurrent insert/remove. TSan clean. ERRORCHECK catches misuse. |
| 52 | [ ] | **Condition variables.** Bounded producer-consumer: 2P, 2C, buffer size 10. | cond_wait/signal/broadcast. while loop (spurious wakeups). Mutex-condvar coupling. Coordination game. | Producer-consumer correct. No busy-wait. TSan clean. while not if. |
| 53 | [ ] | **Task queue.** Function pointer + void* arg. Thread-safe enqueue/dequeue. Shutdown signal. | Function pointers, void * for generic data, queue with mutex+condvar. | Enqueue/dequeue thread-safe. Shutdown wakes all blocked workers. |
| 54 | [ ] | **BOSS — threadpool v1.** pool_create(N), pool_submit(func, arg), pool_destroy(). | Full producer-consumer with threadpool semantics. | 1000 tasks processed correctly. TSan clean. pool_destroy joins all. |

**Rest Day — Week 9 Retrospective**

---

### WEEK 10 — POSIX Threads, Part II

**Deliverable:** threadpool v2 (graceful shutdown, stress-tested)
**Source material:** WS Ch16

| Day | Done | You Build | C/Linux Concepts That Arrive | Miniboss Defeat Condition |
|-----|------|-----------|------------------------------|---------------------------|
| 55 | [ ] | **MPMC scaling.** 4P, 4C. Separate condvars. Throughput measurement. | Multiple condvars on same mutex. Benchmarking. Lock contention. | Throughput measured. Separate condvars advantage explained. |
| 56 | [ ] | **Barriers.** Parallel computation with sync points. | pthread_barrier_init/wait/destroy. Phased computation. | Barrier-synced computation correct. Matches sequential result. |
| 57 | [ ] | **Read-write locks.** Thread-safe hash map. Benchmark vs mutex-only. | pthread_rwlock. Reader-writer problem. Writer starvation. | rwlock faster for read-heavy. Writer starvation demonstrated. |
| 58 | [ ] | **Thread safety audit.** TSan on ALL concurrent code. Fix every race. Explain each. | TSan reports. _Atomic intro. Memory ordering intro. Cleanup handlers. | All code TSan clean. Every race documented: cause, fix, proof. |
| 59 | [ ] | **Graceful shutdown.** Drain mode and immediate mode. Submit-during-shutdown. Double-shutdown. | Shutdown flag pattern. Queue draining. Edge cases in concurrent systems. | Both modes work. No deadlocks. Idempotent. TSan clean. |
| 60 | [ ] | **BOSS — threadpool v2.** 100K tasks, rapid submit/shutdown cycles. | Full concurrent system. | Stress test survived. TSan clean. All edge cases documented. |

**Rest Day — Week 10 Retrospective**

---

### WEEK 11 — Shared Memory, Semaphores & Message Queues

**Deliverable:** ipcbench (IPC benchmark suite)
**Source material:** WS Ch12

| Day | Done | You Build | C/Linux Concepts That Arrive | Miniboss Defeat Condition |
|-----|------|-----------|------------------------------|---------------------------|
| 61 | [ ] | **IPC landscape.** Decision tree for IPC mechanism selection. | POSIX IPC taxonomy. When to use each mechanism. | Decision tree. Justify choice for 5 scenarios. |
| 62 | [ ] | **POSIX shared memory.** Two processes share struct via shm_open+mmap. | shm_open, ftruncate, mmap MAP_SHARED, shm_unlink. No pointers in shm. | Shared struct readable. Cleanup works. Pointer pitfall explained. |
| 63 | [ ] | **Semaphores.** Ring buffer in shm. Semaphore sync (empty/full/mutex). Two processes. | Named and unnamed semaphores. Counting semaphores. | Ring buffer correct with semaphore sync. Data integrity under load. |
| 64 | [ ] | **Multi-process stress test.** 4P, 2C. Handle crashes mid-write. Throughput. | Crash recovery in IPC. Partial writes. Robust semaphore handling. | Survives producer crash. Throughput measured. Leaked semaphores cleaned. |
| 65 | [ ] | **POSIX message queues.** Priority task dispatcher. Async notification. | mq_open/send/receive. Priority. mq_notify. Attributes. | Priority dispatch works. Async notification triggers. Latency measured. |
| 66 | [ ] | **BOSS — ipcbench complete.** Benchmark pipes, shm, mqueues, Unix sockets. | Benchmarking methodology. Data-driven IPC selection. | 4 mechanisms benchmarked. Latency + throughput reported. Analysis of trade-offs. |

**Rest Day — Week 11 Retrospective**

### ⚔️ PHASE 3 BOSS — Multi-Process Log Aggregator (logagg)

N writers → pipes → collector → threadpool → shm ring buffer → display. Handle writer crash, SIGTERM, no races, no deadlocks, no fd leaks.

---

## PHASE 4 — THE MAHORAGA: Network & Capstone (Weeks 12–14)

> *"TCP is a byte stream — like a pipe, but across machines. Everything converges in the capstone."*

**Scaffolding: MINIMAL** — Problem statement only.

---

### WEEK 12 — Socket Programming

**Deliverable:** netcat-lite
**Source material:** man socket(2), tcp(7), udp(7), unix(7)

| Day | Done | You Build | C/Linux Concepts That Arrive | Miniboss Defeat Condition |
|-----|------|-----------|------------------------------|---------------------------|
| 67 | [ ] | **TCP server.** Bind, listen, accept, echo, close. | socket(), AF_INET, sockaddr_in, htons, bind, listen, accept, SO_REUSEADDR. | Accepts from nc, echoes back. strace understood. |
| 68 | [ ] | **TCP client.** Connect, send, receive. DNS with getaddrinfo. | connect(), send/recv, getaddrinfo/freeaddrinfo. Partial send handling. | Connects to echo server. getaddrinfo used. Handles disconnect. |
| 69 | [ ] | **Multi-client server.** Accept-fork-serve, then select() rewrite. | Iterative vs concurrent. accept-fork-serve. select() for multiplexing. | Both handle 5 clients. Fork: no zombies. Select: no busy-wait. |
| 70 | [ ] | **UDP.** Echo server+client. Compare with TCP. | SOCK_DGRAM, sendto/recvfrom. Message boundaries. No connection. | UDP echo works. Message boundaries demonstrated. |
| 71 | [ ] | **Unix domain sockets.** Local control interface. Benchmark vs TCP vs pipes. | AF_UNIX, sockaddr_un, socketpair(). Permission control. | Control interface working. Performance compared. |
| 72 | [ ] | **BOSS — netcat-lite complete.** Listen, connect, UDP, Unix socket modes. | Sockets are file descriptors. Network extends the fd model. | Interoperates with system nc. All modes. Handles errors. ASan clean. |

**Rest Day — Week 12 Retrospective**

---

### WEEK 13 — Advanced I/O & Daemonization

**Deliverable:** watchd (file system watcher daemon)
**Source material:** WS Ch17, Ch14, man epoll(7), inotify(7)

| Day | Done | You Build | C/Linux Concepts That Arrive | Miniboss Defeat Condition |
|-----|------|-----------|------------------------------|---------------------------|
| 73 | [ ] | **Nonblocking I/O.** Nonblocking echo server. Observe busy-wait. Measure CPU. | O_NONBLOCK, fcntl, EAGAIN/EWOULDBLOCK. Why we need event-driven I/O. | Server works but 100% CPU. This motivates epoll. |
| 74 | [ ] | **epoll.** Rewrite with epoll. Compare with select. Level vs edge triggered. | epoll_create1, epoll_ctl, epoll_wait. EPOLLET, EPOLLONESHOT. | 10+ clients. Simpler than select. L-T vs E-T diagrammed. |
| 75 | [ ] | **inotify.** Directory watcher. Real-time file change notifications. | inotify_init, inotify_add_watch. Event types. Buffer sizing. | Reports all changes. Handles 1000 rapid operations. |
| 76 | [ ] | **epoll + inotify.** Single event loop for inotify AND socket connections. | epoll as universal event loop. Event-driven architecture. | Single loop handles both. Both responsive simultaneously. |
| 77 | [ ] | **Daemonization.** Double-fork, setsid, PID file, syslog. SIGTERM/SIGHUP handling. | Daemon lifecycle. Session leader. syslog. PID file management. | Runs as daemon. syslog visible. SIGTERM clean shutdown. SIGHUP reloads. |
| 78 | [ ] | **BOSS — watchd complete.** Daemon with epoll+inotify, control interface, syslog, signals. | Full event-driven daemon. Stress: 10K rapid operations. | watchd complete. Survives stress test. |

**Rest Day — Week 13 Retrospective**

---

### WEEK 14 — CAPSTONE: taskmaster

**Deliverable:** taskmaster (process supervisor)
**Source material:** Everything.

| Day | Done | You Build | What Converges | Miniboss Defeat Condition |
|-----|------|-----------|----------------|---------------------------|
| 79 | [ ] | **Architecture & config.** Design doc. Config parser. Process table. State machine. | File I/O, strbuf, data structures. Plan before building. | Design doc complete. Config parser working. No supervisor code yet. |
| 80 | [ ] | **Core supervisor loop.** Fork/exec processes. SIGCHLD reaping. epoll main loop. | fork/exec (Wk5), signals (Wk7), epoll (Wk13). | 3 processes supervised. State transitions logged. No zombies. |
| 81 | [ ] | **Restart policies.** Auto-restart. Backoff. Max retries → FATAL. Startup timeout. | Timers (Wk7), process lifecycle (Wk5). Backoff algorithms. | Crashing process restarted with backoff. FATAL after N failures. |
| 82 | [ ] | **Control interface.** Unix socket for taskmasterctl. Status, start, stop, restart. | Sockets (Wk12), epoll (Wk13), protocol design. | Control client works. Multiple clients via epoll. |
| 83 | [ ] | **Hardening.** Fork bomb defense (setrlimit). fd exhaustion. Rapid cycling. SIGKILL during shutdown. | Every adversarial skill from 13 weeks. | Adversarial suite passes. Every assumption documented. |
| 84 | [ ] | **FINAL BOSS — taskmaster complete.** Survives adversarial stress testing. Portfolio ready. | **EVERYTHING.** | All features. All sanitizers clean. Stress test survived. v1.0.0 tagged. |

**Rest Day — Final Retrospective**

---

## C Concepts — When They Actually Land

| C Concept | Day | Because You're Building |
|-----------|-----|------------------------|
| Compilation, linking | 1 | hcat (first program) |
| ssize_t, size_t, correct types | 1 | read() returns ssize_t, not int |
| Error checking (errno, perror) | 1 | open() can fail |
| argc/argv, string basics | 2 | hecho needs arguments |
| Buffered I/O loop | 3 | hwc reads and counts in chunks |
| unsigned char, printf formats | 4 | hxxd displays raw bytes |
| getopt(), strtol() | 5 | hhead needs -n 5 option |
| open() flags, mode bits | 7 | hcp creates files with permissions |
| Structs, typedef | 8 | struct stat is first complex struct |
| Bitwise operations | 10 | hchmod manipulates permission bits |
| Recursion, directory I/O | 11 | hfind traverses trees |
| Separate compilation, headers | 12 | Extracting cforge |
| Preprocessor, #ifdef | 12 | platform.h for portability |
| malloc/free, heap | 13 | strbuf needs dynamic allocation |
| realloc, growth strategy | 14 | strbuf_append needs to grow |
| memcpy/memmove, string.h | 15 | strbuf string operations |
| goto cleanup pattern | 19 | hgrep: files AND memory to clean up |
| const correctness | 22 | Retrofitting API contracts |
| GDB, ASan, UBSan, Valgrind | 21 | Debugging all tools systematically |
| Function pointers | 19 | Extensible matching in hgrep |
| pid_t, fork(), exec() | 27-28 | spawner creates processes |
| sigaction, signal masks | 38-39 | sigwatch handles signals |
| pthread_create/join/mutex | 49-50 | threadpool workers |
| Condition variables | 52 | Producer-consumer pattern |
| mmap, shm_open | 32, 62 | Memory-mapped I/O, shared memory |
| Socket API | 67 | netcat-lite networking |
| epoll, inotify | 74-75 | watchd event-driven daemon |

---

## Seacord's Rules — Enforced From Day 1 (Not Taught Separately)

1. **No Undefined Behavior.** Sensei catches it. Compiler catches it. ASan catches it.
2. **Check Every Return Value.** First time you ignore open()'s return, sensei stops you.
3. **Use Correct Types.** ssize_t, size_t, pid_t, off_t — never int where they belong.
4. **Resource Cleanup on All Paths.** From Day 1: if you open it, you close it. Always.
5. **Const Correctness.** Enforced from Day 2. Retrofit in Day 22.
6. **Document Ownership.** Who owns this memory? Who frees it? Enforced from Day 13.

---

## Phase Summary

| Phase | Weeks | Sessions | Deliverables | You Enter As | You Leave As |
|-------|-------|----------|-------------|-------------|-------------|
| THE INITIATE | 1-4 | 1-24 | 8 tools + cforge + strbuf + hgrep | "I've never written C on Linux" | "Working tools, a library, Seacord reflex" |
| THE HUNTER | 5-7 | 25-42 | spawner + memvis + sigwatch + procmon | "I build single-process tools" | "I trace processes through the kernel" |
| THE PREDATOR | 8-11 | 43-66 | pipeline + threadpool + ipcbench + logagg | "I understand one process" | "I build safe concurrent systems" |
| THE MAHORAGA | 12-14 | 67-84 | netcat-lite + watchd + taskmaster | "I build local systems" | "I build networked, supervised, event-driven systems" |

---

## Success Criteria

### Technical Proof
- [ ] 8+ command-line tools built from scratch
- [ ] 7 libraries (cforge, strbuf, spawner, memvis, sigwatch, pipeline, threadpool, ipcbench)
- [ ] 3 advanced tools (netcat-lite, watchd, taskmaster)
- [ ] 3 phase boss integrations
- [ ] All deliverables: full warnings, sanitizer-clean, tested

### Transformation Proof
- [ ] Reads man pages as primary reference
- [ ] Writes C with Seacord discipline by reflex
- [ ] Thinks in fds, processes, and virtual memory
- [ ] Uses strace/GDB/Valgrind reflexively
- [ ] Linux is native territory

### Mahoraga Proof
- [ ] Can read strace output of unfamiliar tools
- [ ] Can design multi-process systems with justified IPC
- [ ] Can identify leaks and races in other people's code
- [ ] Sees universal patterns beneath implementation

### Strategic Proof
- [ ] Decomposes to first principles reflexively
- [ ] Identifies game theory in technical and human systems
- [ ] Stress-tests assumptions before committing
- [ ] Applies adversarial analysis beyond code

### Game Proof
- [ ] 84-day streak survived
- [ ] SELF-BREAK deaths increase over time
- [ ] Majority at B-rank or above
- [ ] All bosses defeated
- [ ] Final boss survived adversarial stress test

---

*"You never studied C. You built Linux tools and C happened. The discipline was enforced from line one. The understanding was earned through building. The patterns transfer everywhere. The adaptation is permanent."*
