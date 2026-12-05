| Device | Location | Codename | Kernel/Author/Name | OS | Android | Pack Method | KernelSU | SUSFS | Hook | KPM | Re:Kernel | BBG | NoMount | VPNHide | Droidspaces | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Xiaomi Redmi 10X 4G | All | merlin | [4.14/Redmi-MT6768/mt6768](https://github.com/Redmi-MT6768/android_kernel_xiaomi_mt6768) | MIUI 12.5.3 | 11 | MKBOOTIMG | Next (legacy) | ❌ | Syscall | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | Stable |
| Xiaomi Redmi 10X 4G | All | merlin | [4.14/Redmi-MT6768/mt6768](https://github.com/Redmi-MT6768/android_kernel_xiaomi_mt6768) | MIUI 12.5.3 | 11 | AnyKernel3 | Next (legacy) | ❌ | Syscall | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | Stable |

**English**:
- The `merlin-stock-aligned` branch targets the Redmi 10X 4G (MT6768), using the stock 4.14.186 defconfig with the eleven (4.14.248) kernel source.
- KernelSU uses the KernelSU-Next legacy branch with manual hook for Non-GKI compatibility.
- SUSFS is disabled by default (incompatible with Droidspaces; the generic patch produces `.rej` on 4.14.248).
- Droidspaces (Linux container / LXC support) is enabled; the config is merged automatically at build time.
- Two build configs are provided: `build-redmi-10x-miui1253-a11.yml` (MKBOOTIMG full boot.img) and `build-redmi-10x-miui1253-a11-ak3.yml` (AnyKernel3 flashable zip). Disable AVB and back up the stock `boot.img` before flashing.

**Chinese**:
- `merlin-stock-aligned` 分支面向 Redmi 10X 4G（MT6768），使用原厂 4.14.186 defconfig 搭配 eleven（4.14.248）内核源码。
- KernelSU 采用 KernelSU-Next legacy 分支 + manual hook，兼容 Non-GKI 老内核。
- SUSFS 默认关闭（与 Droidspaces 不兼容；通用补丁对 4.14.248 会产生 `.rej`）。
- Droidspaces（Linux 容器 / LXC 支持）已开启，config 在编译时自动合并。
- 提供两份构建配置：`build-redmi-10x-miui1253-a11.yml`（MKBOOTIMG 完整 boot.img）与 `build-redmi-10x-miui1253-a11-ak3.yml`（AnyKernel3 卡刷包）。刷入前请关闭 AVB 并备份原厂 `boot.img`。
