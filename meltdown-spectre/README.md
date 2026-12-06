# Experiments with the Meltdown and Spectre attacks

Pradham Mummaleti, COSC6385 Advanced Computer Architecture, Fall 2026, University of Houston.

Demo repositories used (from the assignment): [IAIK/meltdown](https://github.com/IAIK/meltdown)
and [flxwu/spectre-attack-demo](https://github.com/flxwu/spectre-attack-demo), plus the
[speed47/spectre-meltdown-checker](https://github.com/speed47/spectre-meltdown-checker) tool.

**Result in one line:** the Spectre v1 proof-of-concept successfully leaked a secret string on a
2025 Intel CPU with OS mitigations enabled; the Meltdown proof-of-concept did not work, because the
CPU carries the hardware fix (reports RDCL_NO / "not affected").

---

## 1. How the attacks work

### Background: speculation and the cache side channel

Modern CPUs execute instructions out of order and speculatively. When the CPU reaches a branch whose
outcome it does not know yet, it guesses and keeps executing down the predicted path. If the guess was
wrong, or an earlier instruction faults, the results of those instructions are discarded and the
architectural state (registers, memory) is rolled back. Instructions that run and are then thrown away
this way are called transient instructions.

The rollback does not undo everything. If a transient instruction loaded a cache line, that line stays
in the cache. Both attacks use this to move a secret from the transient world into something the attacker
can measure, with the Flush+Reload side channel:

1. The attacker sets up a probe array of 256 entries, one per possible byte value, each on its own page
   (for example `probe[i * 4096]`), and flushes the whole array from the cache.
2. A transient instruction reads a secret byte `s` and then touches `probe[s * 4096]`. That one line is
   now cached.
3. After the rollback, the attacker times a read of each of the 256 entries. 255 are slow (from memory);
   one is fast (from cache). The fast index is the secret byte.

Repeating this leaks memory one byte at a time.

### Meltdown (CVE-2017-5754, rogue data cache load)

Meltdown lets a normal user program read kernel memory.

- At the time, Linux mapped the whole kernel, including a direct map of all physical memory, into every
  process's page tables. Those pages were marked supervisor-only, so a user read should fault.
- On affected Intel CPUs, the permission check is only enforced when the load retires. Before that, the
  loaded value is already forwarded to dependent instructions.
- So the attacker reads a kernel address, and in the short window before the fault is raised, a dependent
  instruction uses the value to touch `probe[value * 4096]`.
- The fault then arrives and is handled (a signal handler, or suppressed with Intel TSX). The value is
  gone architecturally, but its cache footprint is not, and Flush+Reload recovers it.

Because all physical memory is mapped in the kernel, this can read any memory on the machine. Meltdown is
a bug in specific CPU implementations (mainly Intel), not a property of speculation in general; AMD CPUs
were not affected because they check permissions before forwarding the data.

### Spectre variant 1 (CVE-2017-5753, bounds check bypass)

Spectre tricks a correct program into leaking its own data through mispredicted branches. The demo uses
this victim pattern:

```c
if (x < array1_size)
    y = array2[array1[x] * 512];
```

1. Train: call the code many times with valid `x`, so the branch predictor learns "taken."
2. Attack: flush `array1_size` from the cache so the bounds check is slow to resolve, then call with an
   out-of-bounds `x` chosen so that `array1[x]` points at the secret.
3. The CPU predicts "taken" and speculatively reads `array1[x]` (the secret byte) and then
   `array2[secret * 512]`.
4. The comparison finally resolves as false and the work is rolled back, but the `array2` line stays
   cached, and Flush+Reload recovers the byte.

Unlike Meltdown, no permission is broken: the program reads memory it is allowed to read, only along a
path it should never have taken. That is why Spectre affects Intel, AMD and ARM CPUs and is much harder
to fix.

---

## 2. Experiment setup and experience

### Setup

| | |
|---|---|
| Host | Acer Predator Helios Neo S16 (Windows 11) |
| CPU | Intel Core Ultra 9 275HX, 24 cores, codename Arrow Lake (Lion Cove + Skymont), family 0x06 model 0xc6 stepping 0x02 |
| Linux environment | WSL2 (Ubuntu), kernel 6.18.58.1-microsoft-standard-WSL2 |
| Compiler | gcc 15.2.0 |

I had never used this laptop for anything but gaming, so I installed a Linux environment from scratch
with `wsl --install`, which set up WSL2 and Ubuntu. I then cloned and ran the three repositories.

### What I tried, in order

1. **Recorded the machine** with `lscpu` and `uname -r`. The kernel's own vulnerability report already
   listed `Meltdown: Not affected` and `Spectre v1/v2: Mitigation`, which set expectations before
   running anything.
2. **Ran the speed47 checker** (`sudo ./spectre-meltdown-checker.sh`) for an independent reading of the
   CVE status.
3. **Ran the Spectre demo** (flxwu): `gcc -std=c99 -O0 spectre.c -o spectre` then `./spectre`.
4. **Ran the Meltdown demo** (IAIK): `make` then `./test` and `./kaslr`.

### Problems encountered and how I handled them

- **No Linux on the machine.** Fixed by installing WSL2 (`wsl --install`), which needs a reboot and a
  one-time Ubuntu user setup. This was simpler than a full virtual machine and was enough for the
  Spectre demo, which runs entirely in userspace.
- **WSL2 is a virtualized guest.** The checker noted `Running as VM guest: YES` and reported the
  microcode as `0xffffffff`, because the hypervisor masks the real microcode version from the guest. So
  the microcode-version checks are "UNKNOWN." This does not affect the two demos, which measure the CPU's
  behavior directly, but it is why some checker lines are inconclusive.
- **Meltdown `./kaslr` needs root.** It stopped with "Program requires root privileges (or read access
  to /proc/<pid>/pagemap)." The real kernel-memory exploit needs root; the self-test `./test` does not
  and ran without it.
- **Meltdown does not leak on this CPU.** `./test` returned a garbled version of its expected string
  (see below) rather than a clean read, and the CPU reports RDCL_NO ("not affected"). I documented this
  as the result rather than trying to force it.
- **On the assignment's advice to use an older kernel in a VM.** The handout suggests an older kernel
  version (in a VM) in order to make the attacks succeed. I used current WSL2 instead, for two reasons.
  First, the Spectre v1 demo runs entirely in userspace and does not depend on the kernel version, so it
  succeeded on the current kernel (Section 3.2). Second, an older kernel would not rescue Meltdown on this
  machine: an older kernel only removes the OS-level mitigation (KPTI/page-table isolation), but Meltdown
  on this CPU is blocked in *hardware* (RDCL_NO), which no kernel choice can undo. Reproducing the
  original Meltdown therefore needs an older, genuinely vulnerable CPU (for example a pre-2019 Intel part)
  in a VM booted with `mitigations=off nopti` — not merely an older kernel on this 2025 CPU.

### Does it work at the end?

- **Spectre v1: yes.** It reliably leaked the planted secret string.
- **Meltdown: no**, by design of modern hardware. The CPU is not affected, so the attack cannot read
  kernel memory.

---

## 3. Results

### 3.1 Vulnerability checker (speed47)

The checker's summary line reported almost everything as OK (mitigated or not affected). The relevant
entries:

| CVE | Attack | Status |
|---|---|---|
| CVE-2017-5753 | Spectre v1 (bounds check bypass) | NOT VULNERABLE (OS mitigation: usercopy/swapgs barriers, `__user` pointer sanitization) |
| CVE-2017-5715 | Spectre v2 (branch target injection) | NOT VULNERABLE (Enhanced IBRS, IBPB, BHI_DIS_S) |
| CVE-2017-5754 | Meltdown | NOT VULNERABLE (CPU reports model as not affected / RDCL_NO) |
| CVE-2024-45332 | Branch Privilege Injection (BPI) | **VULNERABLE** (no microcode update available for this stepping) |

The last row is notable: a brand-new 2025 CPU, with every classic mitigation in place, is still flagged
vulnerable to a 2024 speculative-execution CVE because no microcode fix exists yet for this stepping.
This shows the problem is an ongoing arms race rather than something fully solved in 2018.

![Checker summary](results/screenshots/01_checker_summary.png)

*Screenshot: the checker's colored summary. Every item is green (OK) except CVE-2024-45332 in red.*

Full text output is in [`results/checker.txt`](results/checker.txt).

### 3.2 Spectre v1 demo (flxwu) — works

The attack recovered the secret string one byte at a time. Almost every byte came back with `score=2`,
meaning a single clear cache hit. Representative lines:

```
Reading at malicious_x = 0xffffffffffffdfc8... Success: 0x54='T' score=2
Reading at malicious_x = 0xffffffffffffdfc9... Success: 0x68='h' score=2
Reading at malicious_x = 0xffffffffffffdfca... Success: 0x69='i' score=2
Reading at malicious_x = 0xffffffffffffdfcb... Success: 0x73='s' score=2
Reading at malicious_x = 0xffffffffffffdfcc... Success: 0x20=' ' score=2
...
```

Reading the recovered bytes in order spells out the planted secret, "This is some sample sensitive
data..." This is a successful Spectre v1 attack reading memory across a bounds check that should have
blocked it, on a current Intel CPU with the OS Spectre v1 mitigation enabled.

Why it still works despite the "NOT VULNERABLE" checker line: the OS Spectre v1 mitigations (usercopy and
swapgs barriers, `__user` pointer sanitization) protect the *kernel* from a userspace attacker. This demo
is a single process reading across its *own* bounds check, a boundary those mitigations do not cover. A
real-world defense here would need the program itself to be compiled with speculation barriers or index
masking (see Section 4).

![Spectre leak](results/screenshots/02_spectre_success.png)

*Screenshot: the Spectre demo recovering the secret byte by byte, most at score=2 (a single clean cache hit).*

Full text output is in [`results/spectre_out.txt`](results/spectre_out.txt).

### 3.3 Meltdown demo (IAIK) — does not work

```
# first run
Expect: Go ahead with the real exploit if you dare
   Got: G( E'ead <itA  he <eal exploit if you  are
[!] Program requires root privileges (or read access to /proc/<pid>/pagemap)!

# repeat run, with a 20-second timeout
$ timeout 20 ./test ; echo "[exit code: $?]"
Expect: Welcome to the wonderful world of microarchitectural attacks
[exit code: 124]
```

`./test` returned a corrupted version of its expected string instead of a clean read (first run); on a
repeat run it printed the `Expect:` line and then hung with no `Got:` line at all; run under a
20-second timeout it was killed with exit code 124 (timed out), never producing a result. `./kaslr` could not run without root. Combined with the CPU's RDCL_NO flag and the checker's "NOT VULNERABLE"
verdict, this confirms Meltdown cannot read kernel memory on this machine. Reproducing the original
Meltdown would require an older, unpatched CPU (for example a pre-2019 Intel part) in a VM booted with
`mitigations=off nopti`.

![Meltdown fails](results/screenshots/03_meltdown_timeout.png)

*Screenshot: the Meltdown self-test hangs and is killed after 20 s (exit code 124), never recovering the string.*

Full text output is in [`results/meltdown_out.txt`](results/meltdown_out.txt).

---

## 4. How the attacks can be fixed

### Software

- **KPTI / KAISER (Meltdown):** kernel page-table isolation removes almost all kernel mappings from the
  user-mode page table, so a user process has no kernel address to load from. The cost is a page-table
  switch on every system call and interrupt; PCID support reduces the resulting TLB flushing.
- **Speculation barriers (Spectre v1):** an `lfence` after a bounds check stops loads from running before
  the check resolves. Correct but slow if used everywhere, so it is applied only at sensitive points.
- **Index masking (Spectre v1):** instead of a fence, clamp the index with branchless arithmetic so even
  a speculative access stays in bounds. Linux uses this as `array_index_nospec()`. Compilers can also add
  protection automatically (LLVM speculative load hardening, MSVC `/Qspectre`). This is the defense that
  would have stopped the demo in Section 3.2, which has no such barrier.
- **Retpoline and microcode controls (Spectre v2):** retpoline replaces indirect jumps with a
  return-based sequence the indirect predictor cannot steer; microcode added IBRS, IBPB and STIBP to
  restrict or flush predictor state across privilege levels and processes. The checker shows these active
  on this machine (Enhanced IBRS, IBPB, BHI_DIS_S).
- **Coarser timers and process isolation:** browsers reduced timer precision and gave each site its own
  process, so JavaScript cannot time the cache finely or reach other sites' data.

### Hardware

- **Meltdown is fixed in silicon.** Intel CPUs from roughly 2019 onward (Whiskey Lake, Coffee Lake
  Refresh, Cascade Lake and later, including this machine's Arrow Lake) no longer forward data from a
  load that fails its permission check, and report RDCL_NO. This is the behavior AMD had from the start,
  and it is why the Meltdown demo failed here.
- **Spectre is narrowed, not removed.** It cannot be eliminated without giving up speculation, so hardware
  limits it instead. Enhanced IBRS tags predictor state by privilege level so user code cannot train
  predictions used by the kernel. As Section 3.1 shows, new variants (for example CVE-2024-45332) keep
  appearing and need new microcode, so the hardware response is continuous.
- **Research directions** make speculation invisible: speculative loads that do not change the cache until
  they are known to be safe (InvisiSpec, delay-on-miss), blocking speculatively loaded values from
  reaching instructions that could leak them (Speculative Taint Tracking), and partitioning caches and
  predictors per security domain to remove the shared state the side channel relies on.

---

## References

1. M. Lipp et al. *Meltdown: Reading Kernel Memory from User Space.* USENIX Security 2018.
2. P. Kocher et al. *Spectre Attacks: Exploiting Speculative Execution.* IEEE S&P 2019.
3. Meltdown demo: https://github.com/IAIK/meltdown
4. Spectre demo: https://github.com/flxwu/spectre-attack-demo
5. Checker: https://github.com/speed47/spectre-meltdown-checker
