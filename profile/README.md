# 从芯片说明到可运行的编译器

[**CADI**](https://github.com/cadi-compilers/cadi) 是一套让 AI Agent 协作开发编译器的工作流。Agent 从一份芯片说明和一组带参考结果的 Triton 算子出发，分工设计中间表示、实现优化和代码生成。它们运行编译出的程序，将输出与参考结果比对，再根据失败用例修复编译器。

[**Triton2RV**](https://github.com/cadi-compilers/triton2rv) 是我们用 CADI 开发的编译器。它支持大模型推理常用的 Triton 子集，生成面向进迭时空（SpacemiT）K3 A100 核心的 RISC-V 原生程序。

我们在 QEMU 中[验证了 500 个算子](https://github.com/cadi-compilers/triton2rv#测试与复现)，随仓库发布的 **2,734 个用例全部通过**。这次验证未测量实板性能。

## 从一个算子看起

一个 Triton 程序块能处理 128 个元素，输入却只有 17 个。生成的代码怎样避免越界？

在[绝对值算子](https://github.com/cadi-compilers/triton2rv/blob/main/ops/suite/dev/absolute_kernel.py#L10-L20)里，`mask = offsets < n_elements` 限制了读写范围。沿着[编译示例](https://github.com/cadi-compilers/triton2rv#从-triton-源码追到汇编)找到 FP32 版本的汇编，就能在向量加载和存储指令中看到对应的掩码操作数 `v0.t`。

[运行 Triton2RV](https://github.com/cadi-compilers/triton2rv#先跑一个算子) · [试跑 CADI 工作流](https://github.com/cadi-compilers/cadi#试跑工作流) · [Triton 算子语料](https://github.com/cadi-compilers/triton-ops) · [了解 Agent 如何协作](https://github.com/cadi-compilers/cadi/blob/main/docs/WORKFLOW.md)

## 致谢

感谢 [OpenXiangShan XSCC（香山编译器）团队](https://github.com/OpenXiangShan/xscc) 在项目开发与技术讨论中提供的支持与帮助。

<details>
<summary>English</summary>

## From a chip specification to a working compiler

We use [**CADI**](https://github.com/cadi-compilers/cadi/blob/main/README.en.md) to coordinate AI agents building a compiler. Starting with a target specification and Triton kernels with reference outputs, the agents design intermediate representations, implement optimizations and code generation, then run the compiled programs and use failing cases to fix the compiler.

We built [**Triton2RV**](https://github.com/cadi-compilers/triton2rv/blob/main/README.en.md) with CADI. It compiles a subset of Triton used in LLM inference into native RISC-V programs for the A100 cores of the SpacemiT K3.

In a [QEMU correctness run](https://github.com/cadi-compilers/triton2rv/blob/main/README.en.md#tests-and-reproduction), all **2,734 test cases across 500 kernels** in the bundled corpus ran and passed their output checks. This run did not measure performance on hardware.

### Follow one kernel

A Triton program handles a block of 128 elements, but the input has only 17. How does the generated code avoid out-of-bounds accesses?

The [absolute-value kernel](https://github.com/cadi-compilers/triton2rv/blob/main/ops/suite/dev/absolute_kernel.py#L10-L20) guards its loads and stores with `mask = offsets < n_elements`. [Trace the FP32 kernel to assembly](https://github.com/cadi-compilers/triton2rv/blob/main/README.en.md#trace-a-triton-kernel-to-assembly) and look for the corresponding `v0.t` operand on the RISC-V vector loads and stores.

[Run Triton2RV](https://github.com/cadi-compilers/triton2rv/blob/main/README.en.md#run-your-first-operator) · [Try CADI](https://github.com/cadi-compilers/cadi/blob/main/README.en.md#try-the-workflow-engine) · [Triton operator corpus](https://github.com/cadi-compilers/triton-ops) · [How the agents work together](https://github.com/cadi-compilers/cadi/blob/main/README.en.md#how-the-workflow-builds-a-compiler)

### Acknowledgements

We thank the [OpenXiangShan XSCC team](https://github.com/OpenXiangShan/xscc) for their support and technical guidance throughout this work.

</details>
