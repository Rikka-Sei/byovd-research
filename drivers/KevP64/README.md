# 驱动分析 — kEvP64.sys（PowerTool）

## 文件信息

| 字段 | 内容 |
|------|------|
| 文件名 | `kEvP64.sys` |
| 大小 | 173,776 字节 |
| SHA-256 | `4481be859fb73b26d43769a86a9186f8f8ea71a58fcb6c3bd7dc9045c12f8996` |
| PE 类型 | PE32+ 原生 x86-64 |
| CompanyName | PowerTool |
| ProductName | PowerTool |
| FileVersion | 1.0.1.0 built by: WinDDK |
| PDB 路径 | `d:\dev\dev\pt64\kevp64\objchk_win7_amd64\amd64\kEvP64.pdb` |
| CVE | 未分配 |

## 设备名称

```
\Device\kEvP64
\DosDevices\kEvP64   →   \\.\kEvP64（用户态访问路径）
```

## 支持的 Windows 版本

来自驱动内部日志字符串：
- Windows 7（各 SP）
- Windows 8
- Windows 8.1
- Windows 10（通用版本检测路径）

## IOCTL 列表

### 0x00222C34 — 终止进程

```
CTL_CODE(FILE_DEVICE_UNKNOWN, 0xB0D, METHOD_BUFFERED, FILE_ANY_ACCESS)

输入 : DWORD  pid       — 目标进程 PID
输出 : DWORD[2]         — 可忽略
效果 : 从内核态调用 ZwTerminateProcess，绕过 PPL 及用户态自保护
```

驱动对未知功能码返回 `[kEvP64] Unknown IOCTL: 0x%X (%04X,%04X)` 日志，可通过枚举测试发现更多有效 IOCTL。

## 内核能力（来自二进制字符串分析）

| 能力 | 依据 |
|------|------|
| 终止任意进程 | IOCTL 0x222C34、`PsLookupProcessByProcessId`、`ObOpenObjectByPointer` |
| 枚举过滤驱动 | `FltEnumerateFilters` |
| 读取 MBR | `\Device\Harddisk0\DR0`、`ATA READ MBR FAILED` |
| 注册进程/线程/模块回调 | `PsSetCreateProcessNotifyRoutine`、`PsSetCreateThreadNotifyRoutine`、`PsSetLoadImageNotifyRoutine` |
| 注销注册表回调 | `CmUnRegisterCallback` |
| APC 注入 | `KeInsertQueueApc` |
| 挂起 / 恢复进程 | `PsSuspendProcess`、`PsResumeProcess` |
| 检测受保护进程（PPL） | `PsIsProtectedProcess` |
| 注册关机通知 | `IoRegisterShutdownNotification` |
| 对象类型查询 | `ObGetObjectType`、`ObQueryNameString` |

## 滥用步骤

1. 将 `kEvP64.sys` 落盘（如 `%TEMP%`）。
2. 通过 `sc create` / `NtLoadDriver` 加载，或利用已安装的 PowerTool 实例。
3. 以 `GENERIC_READ|GENERIC_WRITE` 打开 `\\.\KevP64`。
4. 通过 `CreateToolhelp32Snapshot` 枚举目标安全产品 PID。
5. 对每个 PID 执行 `DeviceIoControl(handle, 0x222C34, &pid, 4, ...)`。

安全产品在用户态守护进程来不及重启前已被内核态代码终止。
