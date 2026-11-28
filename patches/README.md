# VIctory-anyGPU：性能优化补丁

本包包含针对 `crates/victory-gpu/src/host.rs` 的两项独立源码补丁。

## 补丁列表

### `patches/performance/host/host_join_ranges_in_place.patch`

优化 `join_ranges()`：保留原有过滤、排序、区间合并规则，改为在原 `Vec` 内原地压缩结果，避免额外创建一个与输入区间数量相同容量的临时 `Vec`。

### `patches/performance/host/relay_worker_no_fences_vec.patch`

优化 `relay_worker()`：不再为每轮检查创建 `Vec<Option<u64>>` 来复制 flight fence 值。改为直接遍历 `LINE` 中的条目并查找第一个尚未完成的 flight，避免每轮检查的临时堆分配。原来的顺序判定和等待目标保持一致。

## 应用说明

这些文件是源码补丁，不是可执行程序，也不是运行时配置。仅将 `.patch` 文件上传到 GitHub 仓库不会自动应用优化。需要把补丁应用到 `crates/victory-gpu/src/host.rs`，再按项目原有方式重新构建程序。补丁本身不需要放在程序运行目录，也不会在程序运行时反复调用。

## 静态检查范围

- `host_join_ranges_in_place.patch`：对照当前 `main` 分支 `join_ranges()` 实现检查，保留过滤空区间、排序、合并重叠/相邻区间及结果顺序。
- `relay_worker_no_fences_vec.patch`：对照当前 `main` 分支 `relay_worker()` 与 `landable()` 实现检查；新旧 `landable` 判定在 97,655 组穷举输入下结果一致，包括空序列、未完成 fence、已完成 fence 和非 flight 条目对应的 `None`。

未声称完成 Rust 编译、程序运行或 FPS 实测。
