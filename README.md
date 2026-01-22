# Supplementary Material for  
**“Measuring the Impact of Implementation on Ethereum Execution Clients”**

This repository contains the supplementary datasets used in the paper *“Measuring the Impact of Implementation on Ethereum Execution Clients”*.  
The data supports the opcode-level performance analysis of Ethereum execution clients, specifically **Geth** and **Reth**, based on replaying 100,000 mainnet blocks on identical hardware.

The datasets are provided to enable transparency, reproducibility, and further analysis beyond the summarized results reported in the paper.

---

## Data Files

### 1. `opcode_stats.csv`

This file corresponds to **Table XIV** in the paper appendix.  
It provides **complete opcode-level execution statistics** aggregated over 100,000 replayed mainnet blocks.

**Columns:**
- **Opcode**: EVM opcode name.
- **Geth Total Time (ns)**: Total execution time of the opcode in Geth (nanoseconds).
- **Reth Total Time (ns)**: Total execution time of the opcode in Reth (nanoseconds).
- **Execution Count**: Number of times the opcode was executed.
- **Geth Share (%)**: Percentage of total execution time contributed by this opcode in Geth.
- **Reth Share (%)**: Percentage of total execution time contributed by this opcode in Reth.

This dataset is used for identifying dominant opcodes and analyzing execution-time skew.

---

### 2. `opcode_ratios.csv`

This file corresponds to **Table XV** in the paper appendix.  
It reports **relative performance ratios** between Geth and Reth for each opcode.

**Columns:**
- **Opcode**: EVM opcode name.
- **Ratio Geth / Reth**: Values greater than 1 indicate the opcode is slower in Geth.
- **Ratio Reth / Geth**: Values greater than 1 indicate the opcode is slower in Reth.

This dataset is used to identify opcodes with the largest performance disparities between implementations.

---

### 3. `geth_top5_total_time.csv`

Top 5 opcodes in **Geth** ranked by **total execution time**, including subtotal and overall execution time.

**Columns:**
- Opcode
- Total execution time (ms)
- Average execution time per call (ns)
- Share of total execution time (%)
- Execution count

This file supports the analysis of cumulative execution cost in Geth.

---

### 4. `reth_top5_total_time.csv`

Top 5 opcodes in **Reth** ranked by **total execution time**, including subtotal and overall execution time.

The schema matches `geth_top5_total_time.csv`.

---

### 5. `geth_top5_avg_time.csv`

Top 5 opcodes in **Geth** ranked by **average execution time per call**.

This dataset highlights opcodes with high per-invocation cost, regardless of execution frequency.

---

### 6. `reth_top5_avg_time.csv`

Top 5 opcodes in **Reth** ranked by **average execution time per call**.

This file is used to compare per-call latency characteristics across implementations.

---

### 7. `reth_slower_than_geth.csv`

Opcodes for which **Reth is significantly slower than Geth**, ranked by execution-time ratio.

**Column:**
- **Time Usage Ratio (Reth / Geth)**

Values greater than 1 indicate higher execution cost in Reth.

---

### 8. `reth_faster_than_geth.csv`

Opcodes for which **Reth is significantly faster than Geth**, ranked by execution-time ratio.

**Column:**
- **Time Usage Ratio (Geth / Reth)**

Values greater than 1 indicate higher execution cost in Geth.

---

## Notes

- All measurements were obtained under identical hardware and workload conditions.
- Execution times are aggregated over 100,000 replayed Ethereum mainnet blocks.
- The datasets are intended for research and analysis purposes.
