# 7K 管理器 2.34.5 更新日志（2026-12-02）

> GitHub Release 标题建议：
> **7K 管理器 2.34.5｜修复橘子 ROM「未安装」误报 + 隐藏加固测试版**

## 摘要

本次更新包含三部分：

1. 修复橘子 ROM 上「镜像刷入成功、模块已加载，但首页仍显示未安装」的内核解析 bug。
2. 本地修补/恢复产物文件名由 MilkSU 改为 7K。
3. 移植 MilkSU 0.2.6 的隐藏加固（测试版）：随机原生库布局、JNI_OnLoad 动态注册、可读词表隐藏包名。

其中解析修复已在橘子实机验证；隐藏加固目前完成源码、构建和离线验证，实机「自身隐藏」流程仍属测试阶段。

---

## 一、修复：packages.list 短行导致管理器身份更新中止

### 根因

橘子的 `/data/system/packages.list` 里存在只有「包名 UID」两列的短行。旧读取器越过换行继续读，把下一行包名粘到 UID 后面，`kstrtou32` 失败，整轮管理器身份更新提前结束。

日志表现：

```text
MilkSU: update_uid: uid parse err
```

结果就是：内核模块已经 Live、Shell 也能拿到 Root，但管理器首页仍显示「未安装」。

### 修复

- 新增 `kernel/manager/package_list.h`：按换行界定记录，只取前两列，支持 CRLF、可选列、末行无换行、分块读取。
- `kernel/manager/throne_tracker.c` 改用新读取器；完整读取成功后才进入身份更新。
- 解析或读取失败时丢弃整批记录，不提交部分结果。
- 保留现有的 UID、签名和管理器身份校验。

### 覆盖范围

- 8 个 KMI 的 `kernelsu.ko` 全部用修订源码重编：`android12-5.10` 到 `android17-6.18`。
- 6.12 模块 SHA-256：

```text
f85094f9f3cf4d4fcb15a8d766285d24e65156d329b304206a1d161c2b68817a
```

### 实机验证

橘子设备同一次 7K 启动中确认：

- 首页显示版本：`32804-6`
- `kernelsu` 模块：Live 503808
- `su -c id`：`uid=0(root) gid=0(root)`
- SELinux 上下文：`u:r:ksu:s0`

---

## 二、本地修补产物改名

默认输出文件名由：

```text
milksu_patched_YYYYMMDD_HHMMSS.img
milksu_restore_YYYYMMDD_HHMMSS.img
```

改为：

```text
7K_patched_YYYYMMDD_HHMMSS.img
7K_restore_YYYYMMDD_HHMMSS.img
```

只改默认文件名，修补/恢复逻辑不变。

---

## 三、隐藏加固（测试版，移植自 MilkSU 0.2.6）

### 1. 随机原生库布局

- 隐藏 APK 不再写入固定的 `assets/.native-libraries` 映射资产。
- 改用受 APK 签名保护的 64 位 seed，生成同长度的随机 `libxxxx.so` 名称。
- 隐藏版启动时从 APK 自身读取 seed，映射 `libkernelsu.so`、`libksud.so`、`libadbroot.so` 的角色。
- 仍兼容旧隐藏版的 v1 `assets/.native-libraries` 映射，可在旧隐藏版上更新。

### 2. JNI_OnLoad 动态注册

- `libkernelsu.so` 改为 `JNI_OnLoad` + `RegisterNatives`。
- 动态符号表只导出 `JNI_OnLoad`，不再导出 `Java_*` 方法。
- 7K 自己的 `uiMaskState` / `setUiMask` 也包含在动态注册表中。

### 3. 隐藏包名更像正常应用

隐藏后的包名由随机字母改为可读词表组合，例如：

```text
com.cedarbrook.quicknotes
```

### 4. 原生路径统一映射

`AppZygotePreload`、`KsuCli`、`RootCommandExecutor`、`ManagerHiding` 全部改为按 seed 映射查找原生库路径，隐藏后 `libksud.so` / `libadbroot.so` / `libkernelsu.so` 被改名也能正常工作。

### 测试状态

- 源码、构建、离线测试通过。
- 实机「自身隐藏」流程尚未完成验收，建议作为测试版发布。
- 建议先确认普通管理器能打开、首页 `32804-6`、Root 正常，最后再测试自身隐藏。

---

## 四、验证结果

- 370 个管理器 JVM 测试全部通过。
  - 包含 8 个原生库映射测试。
  - 包含 1 个隐藏 APK 重打包/签名测试。
- 8 个 KMI 的 DDK 构建全部通过。
- `libkernelsu.so` 动态导出符号确认只有：

```text
JNI_OnLoad
```

- 隐藏重打包测试通过：随机库名、seed comment、ELF `DT_NEEDED` / `SONAME` 改名，签名后 seed 仍可读。
- 6.12 内嵌模块仍为 `f85094f9…`，`libksud.so` 仍包含 `7K_patched_`。

---

## 五、产物

| 用途 | 文件 | SHA-256 |
|---|---|---|
| 稳定版（解析修复，实机已验证） | `7kimisu_v2.34.5-7K-package-list-fix-arm64.apk` | `53eafd6b40283d5a062098eaa113cbd2a40944c845d2ea25ac14cff708f1b6a9` |
| 测试版（解析修复 + 改名 + 隐藏加固） | `7kimisu_v2.34.5-7K-stealth-0.2.6-arm64.apk` | `4aba38deecdd484fa15ae12355a332caeb882b195db66b7dd37575d88b900348` |

通用信息：

- 包名：`com.sevenk.core`
- 版本：`2.34.5 / 2340050`
- 签名证书 SHA-256：`e7b45c73e84876f660352c37a9049356422eff99eb7289ef33bb6e508e03120c`
- 内嵌 6.12 模块 SHA-256：`f85094f9f3cf4d4fcb15a8d766285d24e65156d329b304206a1d161c2b68817a`

---

## 六、升级与刷写注意

1. **只安装 APK 不会更新内核模块。**
   要获得 `packages.list` 解析修复，请在管理器里执行一次「直接安装」，不要用「本地修补」。

2. **本地修补只生成镜像，不安装 `/data/adb/ksud`。**
   第一次安装、换版本或用户态损坏时，请使用「直接安装」。

3. **旧镜像不要再刷：**

   ```text
   milksu_patched_20261201_180205.img
   ```

   它里面是旧的 `0dc607bc` 模块，不含本次解析修复。

4. 稳定版与测试版同包名、同签名，可直接覆盖安装。版本号相同，系统可能不提示「更新」，装完以首页版本和实际行为为准。

5. 测试版隐藏加固建议最后再开启。隐藏后包名会变成随机词，出问题可用 ADB 按包名卸载，或在隐藏版里关闭隐藏。

---

## 七、已知限制

- 隐藏加固为测试功能，实机「自身隐藏」流程尚未完成验收。
- 本地修补不会安装用户态组件。
- 旧隐藏版的固定映射资产仍可读取，但新隐藏版不再生成该资产。

---

## 参考

隐藏加固逻辑参考 MilkSU 0.2.6（`Xiaogugtfgdfhgrh/MikSU`）。解析修复与 7K 品牌、mount_hide、首页状态、安装结果分阶段等现有功能保持不变。
