# Judge Server & Sandbox Configuration

The `tyyoj-judge` daemon is an autonomous judging worker written in Rust that communicates with `tyyoj-backend` over the TCP Bridge protocol (`!I` + zlib compressed JSON) on port 9999.

---

## Memory Limit Measurement & Immediate MLE Enforcement

TYYOJ implements strict kernel-level memory monitoring:
1. **Kernel Accounting**:
   - `wait4` kernel statistics (`ru_maxrss`).
   - `/proc/<pid>/status` periodic sampling (`VmHWM` for peak Resident Set Size and `VmPeak` for peak Virtual Memory size).
2. **Resource Limits (`setrlimit`)**:
   - `RLIMIT_STACK`: Set to `66060288` bytes (63 MiB) for stack overflow safety.
   - `RLIMIT_AS`: Address space cap set to `memory_limit_kb * 1024`.
3. **Immediate SIGKILL Termination**:
   - If `/proc/<pid>/status` indicates `VmHWM` or `VmPeak` exceeds `memory_limit_kb`, or if the process triggers `SIGSEGV`/`SIGABRT` upon memory allocation exhaustion, the judge sends an immediate `SIGKILL` to the child process.
   - The testcase verdict is set to **`MLE` (Memory Limit Exceeded)**.
   - The peak memory consumed is recorded and reported back to backend and frontend.
   - Unless `short_circuit: true` is explicitly configured on the problem or batch (`problems.short_circuit` defaults to `false`), remaining testcases continue evaluating so full diagnostics, per-case metrics, and up to 512-character checker/I/O previews are preserved; failed batches still award `0` batch points when partial points are disabled for that batch.
4. **Worker Attribution & Diagnostics**: Each graded submission records the executing `judge_name` and structured per-case `case_number`, `batch_id`, `max_points`, `checker_feedback`, `input_preview`, `expected_preview`, and `output_preview` (bounded at 512 characters).

---

## Bundled `testlib.h` & Partial Point Checkers (`quitp`)

- **Zero-Network Local Header**: `testlib.h` is bundled directly in `tyyoj-shared/assets/testlib.h` and installed at `/usr/local/include/testlib.h` inside both `tyyoj-judge` and `tyyoj-ide-runner` containers (with an embedded compile-time fallback for host test environments).
- **Strict Custom Checker Failure Semantics**: Problems specifying `custom`, `bridged`, or `themis` checkers (or a non-empty `custom_checker_file`) never fall back to standard diff evaluation if the checker source or compiled binary is missing or fails to compile (`IE` verdict + structured diagnostics).
- **Partial Scoring (`PA`)**: Exit codes from `testlib.h` map `0` -> `AC`, `1` -> `WA`, `2`/`4` -> `WA` (presentation/dirt), `3` -> `IE` (checker failure), and `7` (`quitp()`) -> `PA` with fractional ratio extraction (both direct `0.0..=1.0` weights and percentage strings such as `0.5000%`).
