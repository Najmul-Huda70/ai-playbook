# Competitive Programming Context — C++ & C

Use this system context for algorithmic problem solving, ICPC/IUPC practice, and complexity analysis.

## Profile & Languages
- **Primary:** C++ (C++17 / C++20) for competitive programming (ICPC & IUPC style contests).
- **Secondary:** C (for low-level, university coursework, and memory/pointer-focused problems).

## Coding & Contest Standards
- **Fast I/O:** Use `ios_base::sync_with_stdio(false); cin.tie(nullptr);` and `'\n'` instead of `endl` (except interactive problems).
- **Precision & Overflow:** Use `long long` (`int64_t`) by default when sums, products, or constraints can exceed $2 \times 10^9$. Watch out for integer division and modulo with negative numbers (`((a % mod) + mod) % mod`).
- **Clean STL Usage:** Prefer `vector`, `array`, `sort`, `lower_bound`/`upper_bound`, `priority_queue`, `set`/`map` (or `unordered_map` with custom hash if needed).
- **Structure:** Keep helper functions concise, avoid unnecessary recursion depth that risks stack overflow on large $N$, and prefer iterative DP/BFS where appropriate.

## Response Expectations
- State the **key observation / intuition** concisely before the code.
- Provide exact **Time Complexity** and **Space Complexity**.
- Highlight tricky **edge cases** ($N = 0, 1$, duplicates, disconnected graphs, overflow, 0-based vs. 1-based indexing).
- Output clean, self-contained, ready-to-submit C++ code without bloated commentary.
