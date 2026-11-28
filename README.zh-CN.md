<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/logo-dark.svg">
    <img src="brand/logo.svg" width="420" alt="Vulcan">
  </picture>
  <h1>Anvil-QN · Qwen3 QK-Norm 混合推理与 35B 混合专家加速芯片家族</h1>
  <p><strong>逐头 QK-Norm、`<think>` 双模推理、投机混合推演与 35B-A3B 门控线性注意力 MoE · Intel Arria 10 GX 平台</strong></p>
  <p>
    <img src="https://img.shields.io/badge/目标器件-Intel_Arria_10_GX_(10AX115N3F40E2SG)-0f766e?style=flat-square" alt="FPGA">
    <img src="https://img.shields.io/badge/全壳时序签核-四温度角_100_MHz%2B_闭合-0f766e?style=flat-square" alt="STA">
    <img src="https://img.shields.io/badge/物理板卡_HIL-PCIe_Gen3x8_%2B_DDR4-1d4ed8?style=flat-square" alt="HIL">
    <img src="https://img.shields.io/badge/异构对标-同口径_EPYC_CPU_与_V100_GPU-334155?style=flat-square" alt="Benchmarks">
    <img src="https://img.shields.io/badge/开源协议-MIT-64748b?style=flat-square" alt="License">
  </p>
  <p>
    <a href="https://github.com/aHappend/vulcan-showcase"><strong>Vulcan 总览</strong></a> · <a href="https://github.com/aHappend/anvil-q">Anvil-Q (LLM)</a> · <a href="https://github.com/aHappend/anvil-e">Anvil-E (编码器)</a> · <a href="https://github.com/aHappend/anvil-en">Anvil-EN (Gemma)</a> · <a href="https://github.com/aHappend/anvil-d">Anvil-D (MLA/MoE)</a> · <a href="https://github.com/aHappend/anvil-qn">Anvil-QN (Qwen3)</a> · <a href="https://github.com/aHappend/bellows-l">Bellows-L</a> · <a href="https://github.com/aHappend/bellows-n">Bellows-N</a> · <a href="https://github.com/aHappend/billet-f">Billet-F</a> · <a href="https://github.com/aHappend/billet-t">Billet-T</a> · <a href="https://github.com/aHappend/crucible-g">Crucible-G</a> · <a href="https://github.com/aHappend/furnace-x">Furnace-X</a> · <a href="https://github.com/aHappend/hammer-v">Hammer-V</a> · <a href="https://github.com/aHappend/rivet-a">Rivet-A</a> · <a href="https://github.com/aHappend/rivet-h">Rivet-H</a> · <a href="https://github.com/aHappend/swage-s">Swage-S</a> · <a href="https://github.com/aHappend/sable">SABLE</a> · <a href="README.md"><strong>English</strong></a>
  </p>
</div>

---

**Anvil-QN** 面向 `Qwen3` 与 `Qwen3.5` 架构演进，硬件原生支持逐头 QK-Norm 归一化、`<think>` 深度思考双模式切换、投机混合推理以及 `35B-A3B` Gated-DeltaNet 稀疏混合专家。

## 在研高并行硅片流水线（`512-MAC` 与原生 `266.67 MHz ddr_clk` 极限压榨批次）

严格遵循真机签核发布准则，以下高并行芯片正处于全模型仿真、Quartus 17.1 全壳四角静态时序收敛或物理上板阶段，完成真机签核后将第一时间入列 `chips/`：

| 芯片代号 | 代际与时钟域 | 硬件极限压榨规格 |
| :--- | :--- | :--- |
| **`ANVIL-QN1-HT`** | Qwen3-0.6B 高并行版（`512 MACs @ 100 MHz`） | 28 层逐头 QK-Norm 与 `<think>` 双模式，512-MAC 阵列、`T=32..64` Prefill 分块与 8 笔 DDR4 预取 |
| **`ANVIL-QN4-HT`** | Qwen3-1.7B 投机推理版（`512 MACs @ 100 MHz`） | `k=0 / k=4` 投机混合推演加速芯片，512-MAC 阵列与高速 Common-Buffer PCIe DMA |
| **`ANVIL-SE1-HT / HT2`** | Qwen3.5-35B-A3B 特装版（`256–512 MACs @ 100–266.67 MHz`） | 混合 Gated-DeltaNet 线性递推 + 稀疏专家引擎，DDR4 状态常驻与 PCIe Gen3x8 专家流式换页 |

## 仓库目录结构

```text
anvil-qn/
├── README.md               # 正式英文技术文档
├── README.zh-CN.md         # 正式简体中文技术文档
├── brand/                  # 浅色/深色自适应矢量品牌标识
├── archive-v2/             # 3.0 之前历史探索版本归档
└── LICENSE                 # MIT 开源协议
```

---
<p align="center"><sub>作者：<strong>郭苏峰（Sufeng Guo）</strong> · <a href="https://github.com/aHappend/vulcan-showcase">Vulcan 硅片成果总览</a> · <a href="LICENSE">MIT 开源协议</a></sub></p>
