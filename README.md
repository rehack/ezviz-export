# 萤石云录像批量导出工具

用**已登录**的萤石云客户端（Ezviz Studio）自动提交“历史录像下载”的界面自动化工具。
不需要 AppKey，不读取账号密码，不关闭客户端。

流程：按日期 + 时间段 → 自动切日期 → 每 5 分钟一段提交下载 → ffprobe 校验 → 断点续跑 → 一键合并。

---

## 1. 开始之前

1. 打开并登录萤石云客户端，保持运行（不要关掉）。
2. 打开设备 `K68413322` 的通道 `1`，进入 **回放** 页面。
3. 客户端停在哪个日期都行，脚本会自己切换。

> 运行期间会操作鼠标键盘（切日期、填时间框、点下载）。电脑别锁屏，也不要抢鼠标。

---

## 2. 启动导出

### 方式 A：双击（最简单）

双击 `start-export.cmd`，按提示输入：

- 日期：`yyyyMMdd`，例如 `20261209`
- 开始时间：`9:15`、`09:15`、`0915`、`09:15:00` 均可
- 结束时间：同上

### 方式 B：命令行带参数

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File E:\codes\ezviz-export\start-export.ps1 -Day 20261209 -FromTime 9:00 -ToTime 18:00
```

启动成功后会显示 **控制器 PID、看门狗 PID、状态目录**，下载在后台继续。

### 参数

| 参数 | 默认 | 说明 |
|---|---|---|
| `-Day` | 必填 | 日期 `yyyyMMdd` |
| `-FromTime` / `-ToTime` | 必填 | 时间段，格式宽松（`9:00`/`09:00`/`0900`/`09:00:00`） |
| `-Tag` | `day<Day>_<from>-<to>` | `state\` 与 `output\` 的子目录名（即 `day20261209_090000-180000`） |
| `-MaxInflight` | `4` | 同时保持的下载任务数 |
| `-MaxAttempts` | `3` | 同一段最多提交几次 |
| `-Hours` | `24` | 运行时限（小时），超时自动停 |
| `-NoWatch` | 关 | 不启动看门狗（默认会自动续跑） |
| `-ResetFatal` | 关 | 清掉 `fatal.txt` 后重跑（确认后再加） |
| `-Serial` | `K68413322` | 设备序列号 |
| `-Channel` | `1` | 通道号 |

### 出现 fatal.txt 后重试

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File E:\codes\ezviz-export\start-export.ps1 -Day 20261209 -FromTime 9:00 -ToTime 18:00 -ResetFatal
```

---

## 3. 查看进度

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File E:\codes\ezviz-export\status.ps1 -Day 20261209 -FromTime 9:00 -ToTime 18:00
```

输出：`Validated / Invalid / Remaining / Inflight / Failed / Fatal` + 逐段状态表
（`downloading` / `queued` / `not-submitted` / `validated` …）。

自定义过 `-Tag` 时追加 `-Tag 你的Tag`。

---

## 4. 停止 / 续跑

**停止**：在状态目录建一个 `stop` 文件（已提交给客户端的下载会继续完成）

```powershell
New-Item -ItemType File -Force -Path "E:\codes\ezviz-export\state\day20261209_090000-180000\stop"
```

**续跑**：用同样参数再启动一次即可——`done.txt` 里记着已完成的段，会自动跳过。

---

## 5. 合并

整段合成一个文件：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File E:\codes\ezviz-export\merge.ps1 -Day 20261209 -FromTime 9:00 -ToTime 18:00
```

按小时分组：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File E:\codes\ezviz-export\merge.ps1 -Day 20261209 -FromTime 9:00 -ToTime 18:00 -Hourly
```

- 想完整解码检查，在命令末尾加 `-FullDecode`
- 合并前会先逐段校验：缺段直接报 `Missing continuous recording at ...`，残缺/时长不符也会报错并停止
- 输出目录：`E:\codes\ezviz-export\output\<Tag>\`
  - 整段：`20261209_0900-1800.mp4`
  - `-Hourly`：`20261209_0900-1000.mp4` … 每小时一个
- 只用 `ffmpeg concat -c copy`（不重编码，很快），合并后用 ffprobe 与「各段 ffprobe 时长之和」比对（±3s）

---

## 6. 工作方式

- **每 5 分钟一段**（萤石免费账号的单次下载上限），默认同时保持 **4 个**下载任务。
- 同一时间只允许一个导出控制器操作客户端。
- **日期处理**：开始前自动点开“日期选择”日历切到目标日期 → 用系统 OCR 回读底部日期确认 → 每次提交前再回读一次；不是目标日期就拒绝提交并停止（绝不下载错误日期）。跨月会自动翻页。
- **时间框**：采用“剪贴板粘贴 + 复制回读校验”，回读不一致不点下载。
- **提交是否成功**：只以 `PLUG.log` 中的下载键为准，不靠截图判断。
- 下载成功后收起萤石窗口；遇到“继续播放”提示自动关闭并暂停画面。
- 每段完成后用 `ffprobe` 校验；损坏或时长不足不计入完成。
- **断点**：`done.txt`，重复启动同一时间自动续跑；校验失败段写 `invalid.txt`（不伪装成完整）。
- 同一段失败达到上限 → 写 `fatal.txt` 并停（不会无限重提）；有 `fatal.txt` 时默认拒绝启动，确认后加 `-ResetFatal` 再跑。
- 看门狗（`watch.ps1`）在控制器异常退出后自动续跑。

---

## 7. 状态目录 `state\<Tag>\`

| 文件 | 含义 |
|---|---|
| `export.log` | 主日志（最有用）：plan / submit / validated / progress / FATAL |
| `controller.pid` · `controller.heartbeat` | 控制器 PID 与心跳（判断是否还活着） |
| `done.txt` | 已完成（validated）的段，一行一个 key |
| `invalid.txt` | 校验失败的段 |
| `fatal.txt` | 致命停机原因（有此文件时 start-export 默认拒绝再跑） |
| `stop` | 停止标志（手工创建） |
| `controller-out.log` / `controller-err.log` | 控制器 stdout / stderr |
| `watch.log` / `watch-out.log` / `watch-err.log` | 看门狗日志 |

---

## 8. 常见问题

- **跑起来但没有下载** → 先看 `state\<Tag>\fatal.txt` 和 `export.log` 最后几行。
  - `无法把客户端切换到目标日期 ... Date verification failed: expected=YYYYMMDD actual=` ：
    这是日期回读失败（OCR 没读到日期）。**2026-12-17 已修复**，见“变更记录”。
  - 如果只是偶发，加 `-ResetFatal` 重跑即可。
- **日期切换后 OCR 读空** → 已修：`ui-helper.ps1` 的 `Read-PlaybackDate` 截图区域改为按窗口宽度自适应
  （`Left + Width*0.515`，宽 `Width*0.15`）；截图前先 `RedrawWindow(0x185)` 强制重绘 + 200 ms。
- **界面状态乱了**（弹窗、最小化）→ 用 `run-ui-task.ps1 -Action probe` / `verifydate` 可做单步自检。

---

## 9. 固定路径

| 项 | 路径 |
|---|---|
| 原始录像（下载落地） | `E:\ezviz-record\K68413322_1_<开始14位>_<结束14位>\*.mp4` |
| 萤石日志 | `D:\Program Files (x86)\Ezviz Studio\log\PLUG.log` |
| ffmpeg / ffprobe | `D:\ffmpeg\bin\ffmpeg.exe` / `D:\ffmpeg\bin\ffprobe.exe` |
| 状态 | `E:\codes\ezviz-export\state\<Tag>\` |
| 合并输出 | `E:\codes\ezviz-export\output\<Tag>\` |

这些路径变了要改对应脚本顶部参数。

---

## 10. 文件清单

| 文件 | 作用 |
|---|---|
| `start-export.cmd` | 双击入口 |
| `start-export.ps1` | 参数输入、环境预检、启动后台任务（控制器 + 看门狗） |
| `export.ps1` | 控制器：分批提交、断点、日志校验、下载结果校验 |
| `watch.ps1` | 看门狗：控制器异常退出后自动续跑 |
| `ui-helper.ps1` | 唯一负责萤石界面操作的脚本（含日期选择与 OCR 校验） |
| `run-ui-task.ps1` | 以指定桌面运行界面子任务，并强制超时回收 |
| `status.ps1` | 进度与逐段状态 |
| `merge.ps1` | 校验并合并（可 `-Hourly` / `-FullDecode`） |
| `ui-helper.ps1.bak-20261217` | 修复前备份 |

---

## 11. 变更记录

- **2026-12-17**　修复日期回读 `Read-PlaybackDate` 两个 bug（`ui-helper.ps1`）：
  1. 日期胶囊截图区域写死 `Left+640, 175x40` → 实际日期牌在 `≈760~905`，只截到“2026-12” → 改按窗口宽度自适应；
  2. 窗口最小化恢复后控件区未重绘（只重绘视频区）→ 截图前 `RedrawWindow(0x185)` + 200 ms。

  修复后：`verifydate` 回读 `20261209` ✅；`start-export.ps1 -Day 20261209 -FromTime 9:00 -ToTime 18:00 -ResetFatal`
  全量跑通 **108/108 validated** → 132 个 mp4、6.28 GB → 合并 `20261209_0900-1800.mp4`（6.4 GB）。
- **2026-11-22**　初版。
