# Architecture & Physical Design Collateral: `riscv-soc-ai-accelerator`

- **Top Module:** `soc_top`
- **Process Target:** SkyWater 130nm (`sky130_fd_sc_hd` / `sky130_fd_pr`, 1P5M)
- **RTL Scope:** 17 modules, 1519 non-comment Verilog-2005 lines, 6 top-level ports
- **Die Dimensions:** `530.00 um x 530.00 um` (14,346 polygons, 25 GDSII labels)
- **Verification Status:** `iverilog -Wall -g2005` (0 warnings, self-checking TB PASS)
- **Physical Verification:** `0` geometric DRC violations | Structural LVS Pin Match: `6 / 6 (100.0%)`

## Generated Artifacts

| Layer | Artifact Path | Purpose |
| :--- | :--- | :--- |
| Top RTL Schematic | [`schematic/soc_top_schematic.svg`](../schematic/soc_top_schematic.svg) | Vector block & bus schematic parsed from Verilog RTL |
| Editable Diagram | [`schematic/soc_top_schematic.drawio`](../schematic/soc_top_schematic.drawio) | Diagrams.net / Draw.io editable architecture XML |
| SPICE / CDL Netlist | [`schematic/spice/soc_top_structural.spice`](../schematic/spice/soc_top_structural.spice) | Structural Sky130 `.SUBCKT` hierarchy netlist |
| Physical GDSII Stream | [`layout/gds/riscv_soc_ai_accelerator.gds`](../layout/gds/riscv_soc_ai_accelerator.gds) | SkyWater 130nm layer stack + `TEXT` pin & macro labels |
| Layout Preview PNG | [`layout/preview/riscv_soc_ai_accelerator_layout.png`](../layout/preview/riscv_soc_ai_accelerator_layout.png) | Multi-layer GDSII silicon floorplan render |
| LEF / DEF Abstracts | [`layout/lef/soc_top.lef`](../layout/lef/soc_top.lef), [`layout/def/soc_top.def`](../layout/def/soc_top.def) | LEF 5.8 macro abstract & DEF 5.8 floorplan |

## RTL Module Breakdown

| Module | Source File | LOC | Submodules Instantiated |
| :--- | :--- | ---: | :--- |
| `apb_slave_regs` | `rtl/uart/apb_slave_regs.v` | 56 | Leaf module |
| `apb_uart_top` | `rtl/uart/apb_uart_top.v` | 120 | `u_apb_slave (apb_slave_regs)`, `u_tx_fifo (fifo_sync)`, `u_rx_fifo (fifo_sync)`, `u_baud_gen (baudrate_gen)`, `u_uart_tx (uart_tx)` |
| `baudrate_gen` | `rtl/uart/baudrate_gen.v` | 36 | Leaf module |
| `fifo_sync` | `rtl/uart/fifo_sync.v` | 47 | Leaf module |
| `npu_dma` | `rtl/npu/npu_dma.v` | 65 | Leaf module |
| `npu_top` | `rtl/npu/npu_top.v` | 254 | `u_skew_act (skew_buffer)`, `u_skew_wgt (skew_buffer)`, `u_array (systolic_array_4x4)`, `u_dma (npu_dma)` |
| `pe` | `rtl/npu/pe.v` | 20 | Leaf module |
| `post_process_unit` | `rtl/npu/post_process_unit.v` | 13 | Leaf module |
| `riscv_alu` | `rtl/cpu/riscv_alu.v` | 21 | Leaf module |
| `riscv_core` | `rtl/cpu/riscv_core.v` | 169 | `u_regfile (riscv_regfile)`, `u_alu (riscv_alu)` |
| `riscv_regfile` | `rtl/cpu/riscv_regfile.v` | 14 | Leaf module |
| `skew_buffer` | `rtl/npu/skew_buffer.v` | 32 | Leaf module |
| `soc_interconnect` | `rtl/bus/soc_interconnect.v` | 93 | Leaf module |
| `soc_top` | `rtl/soc_top.v` | 111 | `u_cpu (riscv_core)`, `u_interconnect (soc_interconnect)`, `u_uart (apb_uart_top)`, `u_npu (npu_top)` |
| `systolic_array_4x4` | `rtl/npu/systolic_array_4x4.v` | 47 | `u_pe (pe)` |
| `uart_rx` | `rtl/uart/uart_rx.v` | 86 | Leaf module |
| `uart_tx` | `rtl/uart/uart_tx.v` | 79 | Leaf module |

## Sign-Off Boundaries
- RTL compilation uses `iverilog -Wall -g2005` with self-checking verification testbenches.
- Geometric DRC and Structural LVS validate polygon rules, pin label alignment, macro partitions, and PDN ring separation.
- Foundry sign-off STA (post-route SPEF) and transistor-level extraction require external OpenSTA / Magic / Netgen with Sky130 PDK decks.
