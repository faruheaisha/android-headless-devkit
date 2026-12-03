# 多 Agent 并发构建、AVD 生命周期与磁盘防膨胀规范

本篇总结自《卢小团 APP》《爸妈专用 APP》《DayNote》多轮无头 Android 实战复盘。
背景教训：在多 Agent（Codex / Antigravity / Claude）并行构建与验收过程中，因每次任务都新建 AVD、复制工程到新 ASCII 目录、保留临时数据库，导致 `D:\AndroidDev` 膨胀到 **150 GB**（14 个 AVD 占 **95.78 GB**，38 个 `lxt-*` 工程副本占 **16.11 GB**，临时文件与缓存占 **10+ GB**）。

---

## 1. 中文/空格路径的两种零膨胀解法（禁止无限复制工程）

Windows 下项目常位于含中文和空格的路径（如 `D:\Vibe Coding\爸妈专用APP\app-project`），直接跑 Gradle / NDK / CMake 会触发编码或路径截断报错。

| 方案 | 做法 | 适用场景 | 磁盘开销 |
|---|---|---|---|
| **NTFS 目录联接（首选）** | `cmd /c mklink /J D:\ugapp "D:\Vibe Coding\爸妈专用APP\app-project"` | 单仓库本地构建，无需改代码 | **0 字节**（纯硬指针，实时同步） |
| **单槽位同步脚本** | 固定一个 `LXT_BUILD_DIR=D:\AndroidDev\build-slot`，每次增量 `rsync/robocopy` | 多端仓库需抽取 `android/` 子目录独立编译 | 仅占 **1 份**（~0.5 GB） |

> **红线**：严禁按分支/Agent 编号（`lxt-f`、`lxt-j1`、`lxt-m`…）无限复制整套工程目录；临时构建槽位在任务归档后应及时清理。

---

## 2. 多 Agent 并发构建锁（`gradle.lock`）

多个 Agent 同时执行 `:app:assembleDebug` 或 `:app:assembleRelease` 时，会争抢 Gradle daemon 内存（16 GB 机器极易 OOM）和全局缓存锁。

实战验证有效的互斥锁模式（Bash）：

```bash
until mkdir /d/AndroidDev/gradle.lock 2>/dev/null; do sleep 20; done
trap 'rmdir /d/AndroidDev/gradle.lock 2>/dev/null' EXIT
```

* 配合 `--no-daemon` 或统一指向同一个 `GRADLE_USER_HOME`（避免 `gradle-home` 与 `gradle-cache` 双份缓存）。
* 构建锁必须在 `EXIT` trap 中释放，防止异常中断导致死锁。

---

## 3. AVD 生命周期管理（防止 95 GB 镜像膨胀）

每个 `x86_64` AVD（含 `userdata-qemu.img.qcow2` + 快照）通常占用 **4 GB ~ 13.5 GB**。

1. **基线复用原则**：全机只需保留 **2 个基线 AVD**（例如 1 个低版本 API 33 手机 + 1 个高版本 API 35 手机/平板）。
2. **无状态启动**：自动化回归验收优先使用：
   * `-no-snapshot-save`：退出时不回写快照，保持镜像体积稳定；
   * 每轮测试前用 `adb shell pm clear <package>` 清空应用状态，而非新建 AVD。
3. **临时 AVD 必须随手销毁**：若因特定 ABI/低内存测试新建了临时 AVD，验收留证后必须执行：
   ```powershell
   avdmanager delete avd -n <temp_avd_name>
   ```
4. **System Image 定期裁剪**：仅保留仍在维护的 API 级别镜像（如 `android-35`），已淘汰的 `android-29`（~3.15 GB）/ `android-33`（~8.17 GB）及时通过 `sdkmanager --uninstall` 清理。

---

## 4. Release 签名门控的负向测试（Negative Test）

仅验证"带测试签名能打通 `:app:assembleRelease`"不够，实战中必须补全**负向门控验证**：

1. **无签名必须失败**：清空签名环境变量后执行 `:app:assembleRelease`，确认构建**非零退出**（证明 release 变体不会悄悄回退使用 debug keystore）。
2. **测试签名 + 无效端点隔离**：注入 `test-release.jks` 与 `LXT_API_BASE_URL=http://example.invalid` 构建，确保测试包不会误连生产后端。

---

## 5. 定期瘦身检查清单

* `D:\AndroidDev\avd`：超过 2~3 个 AVD 时清理过期测试镜像（可释放 70~90 GB）。
* `D:\AndroidDev\projects`：清理已合并/归档的一次性快照目录与 Rust `target/` 目录。
* `D:\AndroidDev\tmp` / `*.log`：清理下载残留的 `sysimg.zip`、`jdk.zip`、`cmdline-tools.zip` 与历史日志。
* `gradle-home\caches`：跨大版本升级 AGP/Gradle 后清理旧版本缓存。
