# How to run the Meltdown and Spectre experiments

Run these on the Acer (Intel CPU). Easiest path is WSL2 or a Linux VM. Spectre
(a single self-contained program) often works even on WSL2; Meltdown needs an
older kernel with mitigations off and a vulnerable CPU, so it is the one most
likely to fail on recent hardware.

Capture a screenshot or copy the text output at every "SCREENSHOT" marker.

## 0. Record the machine

    lscpu | tee cpu.txt
    uname -a | tee -a cpu.txt
    cat /proc/cpuinfo | grep -m1 microcode

SCREENSHOT the lscpu output (CPU model + flags).

## 1. Vulnerability checker (speed47)

    git clone https://github.com/speed47/spectre-meltdown-checker.git
    cd spectre-meltdown-checker
    sudo ./spectre-meltdown-checker.sh | tee ../checker.txt
    cd ..

SCREENSHOT the summary table (the CVE-2017-5753 / 5715 / 5754 lines).

## 2. Spectre demo (flxwu)

    git clone https://github.com/flxwu/spectre-attack-demo.git
    cd spectre-attack-demo
    gcc -std=c99 -O0 spectre.c -o spectre      # -O0 first; if nothing leaks, try -O2
    ./spectre | tee ../spectre_out.txt
    cd ..

A successful run prints the recovered secret, usually
"The Magic Words are Squeamish Ossifrage." one character per line with
"Reading byte ... success". SCREENSHOT it.

## 3. Meltdown demo (IAIK)

    sudo apt-get update && sudo apt-get install -y build-essential
    git clone https://github.com/IAIK/meltdown.git
    cd meltdown
    make
    ./test            # should print the secret string if vulnerable
    ./kaslr           # finds the direct-map offset
    ./reliability     # reliability of the leak
    cd ..

If the CPU is patched, ./test prints garbage or an error instead of the secret.
SCREENSHOT whatever it prints (success OR the failure - both are valid results).

## To really try to make Meltdown work (optional, only in a VM, not WSL2)

Boot an older Ubuntu (18.04, kernel 4.x) in VirtualBox/VMware, and in the VM's
GRUB kernel line add:

    mitigations=off nopti

Then rerun step 3. Even so, a CPU with the Meltdown fix in hardware will not leak.

## Send me

- cpu.txt, checker.txt, spectre_out.txt, and the meltdown output
- the screenshots

I will write sections 2 (setup and experience) and 3 (results) from them.
