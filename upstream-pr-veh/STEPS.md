# 上游 PR 提交步骤（异常记录器）

本地源码仓库 `<ALPINE_SRC>` 已配置两个 remote：

- `origin`：`GooberRF/alpinefaction`（上游仓库）
- `fork`：`jyh9521/alpinefaction`（个人 fork）

主工作树当前处于 `v1.3.0_Bakeapple` 标签的 detached HEAD 状态，且应用了 140 处汉化补丁。

> [!WARNING]
> **切勿直接在已打补丁的主工作树上创建 PR 分支**，否则会把汉化改动一并推上去。请使用 `git worktree` 另开一份干净的独立检出，保持原工作树纹丝不动。

## 1. 创建干净的 worktree

```cmd
cd /d <ALPINE_SRC>
git fetch origin
git worktree add ..\af-pr -b feat/exception-logger origin/master
cd ..\af-pr
```

> [!TIP]
> 直接从 `origin/master` 切分支（而非 fork 的 `master`），新分支天然基于上游最新提交，无需事先同步 fork。

## 2. 复制新增源文件

```cmd
copy "<RF_CN>\upstream-pr-veh\exception_logger.cpp" game_patch\debug\
```

## 3. 应用三处一行改动

**`game_patch/debug/debug.h`**

```diff
 void debug_apply_patches();
 void debug_init();
+void exception_logger_init();
 void debug_cleanup();
```

**`game_patch/CMakeLists.txt`**

```diff
     debug/debug.cpp
+    debug/exception_logger.cpp
     debug/obj_debug.cpp
```

**`game_patch/main/main.cpp`**（放在模块初始化最前面，确保覆盖后续全部初始化流程）：

```diff
     // Init modules
+    exception_logger_init();
     console_apply_patches();
```

## 4. 检查改动范围

提交前务必确认工作区**仅包含以下 4 个文件**：

```cmd
git status --short
```

期望输出：

```text
 M game_patch/CMakeLists.txt
 M game_patch/debug/debug.h
 M game_patch/main/main.cpp
?? game_patch/debug/exception_logger.cpp
```

如果多出任何其他文件，说明串入了无关改动，请先排查。

## 5. 编译验证（可选）

代码与 `build13` 验证版本完全一致，此步骤用于确认在干净的上游 `master` 上同样可以顺利编译：

```cmd
"<VS_BUILDTOOLS>\VC\Auxiliary\Build\vcvarsall.bat" x86
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build > build.log 2>&1
findstr /n /c:"error" build.log
```

## 6. 提交并推送

```cmd
git add game_patch/debug/exception_logger.cpp game_patch/debug/debug.h game_patch/CMakeLists.txt game_patch/main/main.cpp
git commit -m "Log first-chance exceptions that RF's own SEH swallows"
git push fork feat/exception-logger
```

推送完成后，点击终端返回的链接或前往 <https://github.com/GooberRF/alpinefaction/pulls> 创建 Pull Request：

- **base**：`GooberRF/alpinefaction` 的 `master`
- **compare**：`jyh9521/alpinefaction` 的 `feat/exception-logger`
- **正文**：使用 [PR.md](PR.md) 的内容

## 7. 清理 worktree

待 PR 合并或关闭后再清理临时工作树（避免后续无法继续修改提交）：

```cmd
cd /d <ALPINE_SRC>
git worktree remove ..\af-pr
```

原汉化工作树全程未被改动，如需安心确认，可顺手跑一次补丁检查：

```cmd
python "<RF_CN>\patches\apply_patch.py" <ALPINE_SRC> --check
```
