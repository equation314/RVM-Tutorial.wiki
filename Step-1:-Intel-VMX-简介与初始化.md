# Step 1: Intel VMX 简介与初始化

在本阶段，我们将对虚拟化中的基本概念，以及 Intel VMX 指令扩展进行简单介绍。在代码部分，将实现 VMX 模式的启用与关闭。

> 代码：https://github.com/equation314/RVM-Tutorial/commit/ca0d420c82429d0fa111ec5bffc47508491da3ad
>
> 架构手册：[Intel 64 and IA-32 Architectures Software Developer’s Manual (SDM) Vol. 3C](https://cdrdv2.intel.com/v1/dl/getContent/671447), Chapter 23

## 1.1 基本概念

* **Host 模式**：系统的最高特权级，运行 hypervisor。
* **Guest 模式**：比 host 模式特权级低，但能执行 OS 级别的特权指令，运行 guest OS 等需要 OS 级特权操作的软件。
* **Hypervisor**：也叫 virtual-machine monitors (VMM)，运行在具有最高特权级的 host 模式，拥有硬件资源的完全控制权限，并为 guest 软件创建 VCPU 以运行。
* **Guest 软件**：运行在 guest 模式的软件 (一般是一个操作系统，即 guest OS)，比 hypervisor 特权级低，执行特定指令时会被 hypervisor 拦截，在受控情况下访问硬件资源。类比于传统 OS 中的进程，hypervisor 可创建多个 guest OS。
* **VCPU**：由 hypervisor 虚拟出来的，运行 guest 软件所需的 CPU 状态。类比于传统 OS 中的线程，一个 guest OS 可具有多个 vCPU。
* **VM entry**：从 host 模式切换到 guest 模式，开始执行 guest 软件的代码。
* **VM exit**：从 guest 模式切换回 host 模式 (如执行特定指令、发生中断)，开始执行 hypervisor 的代码。

## 1.2 Intel Virtual-Machine eXtensions (VMX)

Intel VMX (也叫 Intel VT-x)，是 Intel 处理器提供的硬件虚拟化的技术。虽然同为 x86 架构，但 AMD 与 Intel 的硬件虚拟化技术不同，AMD 的被称为 SVM 或 AMD-V。

在处理器使能 VMX 后，将具有两种运行模式：

1. VMX root operation：即 host 模式，运行 hypervisor。
2. VMX non-root operation：即 guest 模式，运行 guest 软件。

## 1.3 Hypervisor 工作流程

1. Hypervisor 执行 `VMXON` 指令，使能 VMX，进入 VMX root operation。
2. Hypervisor 执行 `VMLAUNCH`/`VMRESUME` 指令，发生 VM entry，切换到 VMX non-root operation，执行 guest 代码。
3. Guest 软件在发生特定事件后，会导致 VM exit，自动切换回 VMX root operation，hypervisor 需要根据 VM exit 的原因采取进一步操作。
4. Guest 执行完毕，hypervisor 执行 `VMOFF` 指令，退出 VMX 模式。

## 1.4 使能 VMX

### 1.4.1 检查 VMX 支持情况

首先，我们需要检查当前硬件平台是否支持 VMX 指令扩展，这一步又可以细分为两种情况：

* CPU 不支持 VMX
* CPU 支持 VMX，但被 BIOS 禁用

对于 CPU 支持情况，是通过 [`CPUID` 指令](https://en.wikipedia.org/wiki/CPUID#EAX=1:_Processor_Info_and_Feature_Bits) 查询 Processor Info and Feature Bits (`EAX=1`) 中的相关位获知。Rust 可使用 [raw_cpuid](https://docs.rs/raw-cpuid/latest/raw_cpuid/) 库来进行 `CPUID` 各功能的查询:

```Rust
pub fn has_hardware_support() -> bool {
    if let Some(feature) = raw_cpuid::CpuId::new().get_feature_info() {
        feature.has_vmx()
    } else {
        false
    }
}
```

对于 BIOS 支持情况，需要查询 `IA32_FEATURE_CONTROL` MSR 的相关位，具体判断逻辑参见代码与架构手册。代码中也实现了 `Msr` 结构体来对各种 MSR 寄存器 (Model-Specific Registers) 进行读写。

### 1.4.2 执行 VMXON

在执行 `VMXON` 指令前，需要将 `CR4` 的 `VMXE` 位 (13 位) 设为 1，并创建 VMXON region。这是一块 4KB 对齐的特殊内存，其物理地址将作为操作数提供给 `VMXON` 指令。VMXON region 还需要满足特定的格式：前 4 字节的低 31 位需要设置为 VMCS revision identifier，即 `IA32_VMX_BASIC` MSR 的低 31 位。

由于 `VMXON` 的作用范围只有当前 CPU，所以在多核系统中如果有多个 CPU 需要使能 VMX，则需要在相应 CPU 上各自执行一遍 `VMXON` 指令，并提供不同的 VMXON region。因此，代码中实现了 `RvmPerCpu` 和 `VmxPerCpuState` 结构体，用于管理每个 CPU 私有的虚拟化相关状态。(本教程只提供单核的实现)

此外，由于 rvm 是作为一个独立的库，并不具有内存分配功能。所以 rvm 中只会调用内存分配和释放的接口，而具体的实现在 hypervisor 调用时 rvm 时传入，这是通过 `trait RvmHal` 来实现的。除了内存分配外，物理地址和虚拟地址的相互转换也是通过这种方式提供给 rvm 的：

```Rust
// The Interfaces which the underlying software (kernel or hypervisor) must implement.
pub trait RvmHal {
    /// Allocates a 4K-sized contiguous physical page, returns its physical address.
    fn alloc_page() -> Option<PhysAddr>;
    /// Deallocates the given physical page.
    fn dealloc_page(paddr: PhysAddr);
    /// Converts a physical address to a virtual address which can access.
    fn phys_to_virt(paddr: PhysAddr) -> VirtAddr;
    /// Converts a virtual address to the corresponding physical address.
    fn virt_to_phys(vaddr: VirtAddr) -> PhysAddr;
}
```

另外，由于之后配置 VMCS 时也需要分配一个类似的内存区域 (VMCS region)，且格式与 VMXON region 一样，因此代码中用一个 `VmxRegion` 结构体统一这两种用途。

如果在 guest 运行结束后要关闭 VMX，应当先执行 `VMXOFF` 指令，再将 `CR4` 的 `VMXE` 位清除。

### 1.4.3 (可选) 检查相关系统寄存器

在使能 VMX 之前，一般还需要检查相关系统寄存器的某些位设置是否符合要求，并检查 VMX 的一些子功能是否被支持，这不影响 VMX 的使能成功，但便于在使能失败或后续操作失败时排查原因。感兴趣的可以查看相关代码与架构手册。

### 1.4.4 小结

使能 VMX 的一般流程：

1. 执行 `CPUID` 指令，检查 CPU 支持情况。
2. 查询或设置 `IA32_FEATURE_CONTROL` MSR，检查 VMX 是否被 BIOS 禁用。
3. 查询 `IA32_VMX_BASIC` MSR，获取 VMCS revision identifier。
4. 创建 VMXON region，写入 VMCS revision identifier。
5. 设置 `CR4` 的 `VMXE` 位。
6. 传入 VMXON region 物理地址，执行 `VMXON` 指令。

## 1.5 练习

1. 阅读 Intel SDM Vol. 3C, Chapter 23: Introduction to Virtual Machine Extensions (共 4 页)
