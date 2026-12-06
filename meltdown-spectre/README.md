# Experiments with Meltdown and Spectre

Pradham Mummaleti, COSC6385 Advanced Computer Architecture, Fall 2026

## 1. How the attacks work

### Background: speculation and the cache side channel

Modern CPUs execute instructions out of order and speculatively. When the CPU reaches a branch it doesn't know the outcome of yet, it guesses and keeps executing down the predicted path. If the guess was wrong, or an earlier instruction faults, the results of those instructions are thrown away and the architectural state (registers, memory) is rolled back. Instructions that run and then get discarded this way are called transient instructions.

The rollback does not undo everything. If a transient instruction loaded a cache line, that line stays in the cache. Both attacks use this to move a secret out of the transient world into something the attacker can measure. They use the Flush+Reload side channel:

1. The attacker sets up a probe array with 256 entries, one per possible byte value, each on its own page (for example `probe[i * 4096]`), and flushes the whole array from the cache.
2. A transient instruction reads a secret byte `s` and then touches `probe[s * 4096]`. That one line is now cached.
3. After the rollback, the attacker times a read of each of the 256 entries. 255 of them come from memory (slow, a few hundred cycles). One comes from cache (fast, well under 100 cycles). The fast index is the secret byte.

Repeating this for each byte leaks memory one byte at a time.

### Meltdown (CVE-2017-5754, rogue data cache load)

Meltdown lets a normal user program read kernel memory.

- At the time, Linux mapped the whole kernel, including a direct map of all physical memory, into every process's page table. The pages were marked supervisor-only, so a user read should fault.
- On affected Intel CPUs, the permission check is only enforced when the load retires. Before that, the loaded value is already forwarded to dependent instructions.
- So the attacker reads a kernel address, and in the short window before the fault is raised, a dependent instruction uses the value to touch `probe[value * 4096]`.
- The fault then arrives and is handled (with a signal handler, or suppressed with Intel TSX). The value is gone architecturally, but its cache footprint is not, and Flush+Reload recovers it.
- Because all physical memory is mapped in the kernel, this can read any memory on the machine, including other processes. The attacker first needs the kernel's address layout, which is randomized by KASLR. The IAIK demo includes a tool that finds the direct-map offset.

Meltdown is a bug in specific CPU implementations (mainly Intel), not a property of speculation in general. AMD CPUs were not affected, because they check permissions before forwarding the data.

### Spectre variant 1 (CVE-2017-5753, bounds check bypass)

Spectre tricks a correct program into leaking its own data through mispredicted branches. The demo uses this victim code:

```c
if (x < array1_size)
    y = array2[array1[x] * 512];
```

1. Train: call the code many times with valid `x`, so the branch predictor learns "taken."
2. Attack: flush `array1_size` from the cache, so the bounds check takes a long time to resolve, then call with an out-of-bounds `x` chosen so that `array1[x]` points at the secret.
3. The CPU predicts "taken" and speculatively reads `array1[x]` (the secret byte) and then `array2[secret * 512]`.
4. The comparison finally resolves as false, and the work is rolled back, but the line of `array2` stays cached. Flush+Reload recovers the byte.

Unlike Meltdown, no permission is broken. The program reads memory it is allowed to read, only along a path it should never have taken. That is why Spectre affects Intel, AMD and ARM CPUs, and why it is much harder to fix. Other variants follow the same idea with different predictors, for example variant 2 (branch target injection), which poisons the indirect branch predictor so that a victim jumps speculatively to attacker-chosen code.

## 2. Experiment setup and experience

TODO after running. Record:

- Hardware: CPU model and microcode (`lscpu`, `grep microcode /proc/cpuinfo`), host OS.
- Software: VM software and version, guest OS, kernel version (`uname -r`), boot flags used (for example `mitigations=off nopti`), gcc version.
- What the vulnerability checker reported (spectre-meltdown-checker output).
- Every setup tried, each problem hit (exact error messages), what fixed it, and whether each attack worked at the end.

## 3. Results

TODO: screenshots of

- the checker output,
- the Meltdown demo (`test`, `kaslr`, `reliability`), and what happened,
- the Spectre demo leaking the secret string.

## 4. How the attacks can be fixed

### Software

- KPTI / KAISER (Meltdown): kernel page table isolation removes almost all kernel mappings from the user-mode page table. A user process then has no kernel address to load from, so there is nothing for Meltdown to read. The cost is a page table switch on every system call and interrupt; PCID support reduces the TLB flushing that this causes.
- Speculation barriers (Spectre v1): putting an `lfence` after a bounds check stops loads from running before the check resolves. It is correct but slow if used everywhere, so it is applied only at sensitive points.
- Index masking (Spectre v1): instead of a fence, clamp the index with arithmetic that doesn't depend on the branch, so even a speculative access stays inside the array. Linux uses this as `array_index_nospec()`. Compilers can also add protection automatically (LLVM speculative load hardening, MSVC `/Qspectre`).
- Retpoline and microcode controls (Spectre v2): retpoline replaces indirect jumps with a return-based sequence that the indirect predictor cannot steer. Microcode updates added IBRS, IBPB and STIBP to restrict or flush branch predictor state across privilege levels and processes.
- Coarser timers and isolation: browsers reduced timer precision and moved each site into its own process, so JavaScript can't measure cache timing precisely or reach other sites' data in its own address space.

### Hardware

- Meltdown has been fixed in silicon. Newer Intel CPUs (roughly 2019 onward, starting with Whiskey Lake, Coffee Lake Refresh and Cascade Lake) no longer forward data from a load that fails its permission check, and Linux reports them as "Not affected." This is the behaviour AMD CPUs had from the start.
- Spectre cannot be removed without giving up speculation, so hardware fixes narrow it instead. Enhanced IBRS tags predictor state by privilege level, so user code can't train predictions used by the kernel.
- Research designs go further by making speculation invisible: speculative loads don't change the cache until they are known to be safe (InvisiSpec, delay-on-miss), or values loaded speculatively are blocked from reaching instructions that could leak them (Speculative Taint Tracking). Partitioned caches and predictors per security domain remove the shared state that the side channel depends on.

## References

1. M. Lipp et al. Meltdown: Reading Kernel Memory from User Space. USENIX Security 2018.
2. P. Kocher et al. Spectre Attacks: Exploiting Speculative Execution. IEEE S&P 2019.
3. Meltdown demo: https://github.com/IAIK/meltdown
4. Spectre demo: https://github.com/flxwu/spectre-attack-demo
5. Vulnerability checker: https://github.com/speed47/spectre-meltdown-checker
