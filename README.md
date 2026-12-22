# PDC Assignment 2 · The Antivirus Scanner

**CS4172 · Parallel and Distributed Computing**

This C++ program simulates scanning 400 files with four OpenMP threads. The first 360 files are small (1–3 MB) and the final 40 are large (50–70 MB). That ordering makes it possible to see how scheduling affects the amount of work each thread receives.

## Build and run

Use a C++ compiler with OpenMP support. From the repository root, run these commands with GCC.

```bash
g++ -fopenmp code/a2_scan.cpp -o a2_scan
./a2_scan 67
```

The saved Colab runs use seed `67`. The program generates its own workload and does not scan files on your computer.

## Results

1. **Parallel scan.** The serial and parallel versions both counted 6,169,178 suspicious blocks. The largest file was 70 MB. The two reductions use addition and maximum, respectively.
2. **Race condition.** Giving each thread a private `found` counter fixed the shared-counter race. All five verification runs matched the serial count.
3. **Scheduling.** In the comparison run, `static, 1` distributed the large files most evenly. The busiest thread handled 25.9% of the work.
4. **Loop dependencies.** Loop A produced zero errors. Loop B deliberately runs in parallel to demonstrate a dependency on the previous entry. It produced 749,999 incorrect values in the recorded run.

### Work distribution

| Schedule | Thread 0 | Thread 1 | Thread 2 | Thread 3 | Busiest | Speedup bound |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `static` | 6.3% | 6.0% | 6.1% | 81.6% | 81.6% | 1.23× |
| `static, 1` | 25.5% | 24.5% | 25.9% | 24.1% | 25.9% | 3.86× |
| `dynamic` | 23.9% | 27.0% | 24.6% | 24.4% | 27.0% | 3.70× |

The speedup bound is 100 divided by the busiest thread’s percentage. It estimates the limit from work distribution alone. Dynamic scheduling assigns files as threads become available, so the final run recorded 26.1% for the busiest thread.

![Busiest thread's share under each OpenMP schedule](output/chart.png)

## Files

- [Handwritten assignment](hw.pdf)
- [OpenMP source code](code/a2_scan.cpp)
- [Final program output](output/output.txt)
- [Five runs after the race fix](output/part2_after_fix.txt)
- [Colab screenshots](output/screenshots/)
