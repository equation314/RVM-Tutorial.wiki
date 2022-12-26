在本阶段，我们将配置 EPT，实现内存虚拟化，来对 guest 与 hypervisor 进行内存隔离。

> 代码：https://github.com/equation314/RVM-Tutorial/commit/a63808c4e35f206649e30e7891d071cb690bf3e3
>
> 架构手册：[Intel 64 and IA-32 Architectures Software Developer’s Manual (SDM) Vol. 3C](https://cdrdv2.intel.com/v1/dl/getContent/671447), Chapter 28

# 4.1 内存虚拟化概述

## 4.1.1 影子分页 (shadow paging)

## 4.1.2 嵌套分页 (nested paging)

## 4.1.3 对比

# 4.2 Intel EPT 介绍

## 4.2.1 EPT 结构

## 4.2.2 EPT 页表项

## 4.2.3 EPT Violation

## 4.2.4 小结

# 4.3 实现

# 4.4 练习


1. 假设一个 hypervisor 中运行有 4 个 guest VM，每个 guest VM 中运行有 10 个应用 (需要 10 个 guest 页表)，请问在用影子分页方式实现内存虚拟化时，hypervisor 共需维护多少份影子页表？
2. 假设在 guest OS 中启用了 4 级页表，如果 guest 的一次访存 (使用 guest 虚拟地址) 发生了 TLB 缺失，请问分别用以下方法实现内存虚拟化时，最多会导致多少次内存访问？(均为 4 级页表)
    1. 影子分页
    2. 嵌套分页
3. **(需要编码) 在目前的实现中，我们一开始就预先分配好了 guest 的所有物理内存 (`GUEST_PHYS_MEMORY`)，但这样也使得内存利用率不高。请将 guest 物理内存改为按需分配 (on demand)，以提高内存利用率。
    - *提示：你需要在 EPT 中先不建立 gPA 到 hPA 的映射，直到发生 EPT violation 时才建立，并正确处理一些 guest 物理内存段的初始化。*


