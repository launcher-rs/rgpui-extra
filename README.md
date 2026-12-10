# rgpui-extra

[![crates.io](https://img.shields.io/crates/v/rgpui-extra.svg)](https://crates.io/crates/rgpui-extra)
[![docs.rs](https://docs.rs/rgpui-extra/badge.svg)](https://docs.rs/rgpui-extra)
[![license](https://img.shields.io/crates/l/rgpui-extra.svg)](LICENSE-APACHE)
[![downloads](https://img.shields.io/crates/d/rgpui-extra.svg)](https://crates.io/crates/rgpui-extra)
![rgpui](https://img.shields.io/badge/rgpui-1.x-blue)
![rust](https://img.shields.io/badge/rust-1.85%2B-orange)

rgpui 生态的扩展组件库，按需启用 feature，不引入用不到的依赖。

当前组件：

| 组件 | Feature | 说明 |
| --- | --- | --- |
| `updater` | `updater` | 多平台 Release 版本检测与分块下载，核心逻辑零 GUI 依赖 |

## 安装

> 发布状态：仓库版本已升到 `0.2.0`，但 crates.io 索引当前仍只有 `0.1.0`（0.2.0 尚未发布成功）。发布完成前可先用 git 依赖：
>
> ```toml
> rgpui-extra = { git = "https://github.com/launcher-rs/rgpui-extra.git", features = ["updater"] }
> ```
>
> 下面的 `0.2` 示例以发布完成后为准。

```toml
[dependencies]
rgpui-extra = { version = "0.2", features = ["updater"] }
```

GUI 程序如需现成的更新对话框与进度模型，启用 `ui` feature（`ui` 会自动带上 `updater`）：

```toml
[dependencies]
rgpui-extra = { version = "0.2", features = ["ui"] }
```

Feature 说明：

- `updater`：纯逻辑，不依赖 rgpui，CLI 与 GUI 程序都能用。
- `ui`：在 `updater` 之上加入 rgpui 对话框与状态栏进度模型。CLI 程序不要开启，即可完全不引入 rgpui。

## updater 用法

```rust
use rgpui_extra::updater::{Config, check, download_and_stage, run_blocking};

let config = Config::new("launcher-rs/demo", "demo");
// 网络请求是 blocking 的，必须放到后台线程，避免阻塞 UI。
let result = run_blocking(move || {
    let check = check(&config, env!("CARGO_PKG_VERSION"))?;
    if !check.newer {
        return Ok(None);
    }
    let asset = check.asset.context("当前平台没有可用更新包")?;
    let version = check.remote.version_string();
    let staged = download_and_stage(&config, &asset, &version, &config_updates_dir, |progress| {
        // 回调在后台线程执行；GUI 程序应在此只做线程安全的消息投递。
        println!("{}", progress.label());
    })?;
    Ok(Some(staged))
})
.await;
```

`Config` 可覆盖的字段：

| 字段 | 说明 |
| --- | --- |
| `repository` | 仓库路径，如 `launcher-rs/rumark` |
| `provider` | 发布平台，默认 `Provider::GitHub` |
| `app_name` | 应用名，用于推导默认资产名 |
| `executable_name` | 压缩包内可执行文件名称 |
| `user_agent` | HTTP User-Agent |
| `asset_name` | 覆盖默认资产名，跨平台统一命名时使用 |
| `custom_mirrors` | 用户自定义镜像前缀列表 |
| `use_mirrors` | 是否启用镜像中转，默认 `false` |

默认资产名按平台推导：`{app}-windows-x86_64.zip`、`{app}-linux-x86_64.tar.gz`、`{app}-macos-aarch64.tar.gz`。

### 发布平台

`provider` 决定 Release API / 发布页地址与 JSON 解析方式，默认 GitHub：

| 平台 | 写法 | API |
| --- | --- | --- |
| GitHub | `Provider::GitHub` | `api.github.com/repos/.../releases/latest` |
| Gitee | `Provider::Gitee` | `gitee.com/api/v5/repos/.../releases/latest` |
| GitLab.com / 自托管 | `Provider::GitLab { base_url }` | `<base>/api/v4/projects/<编码路径>/releases/permalink/latest` |
| Gitea / Forgejo 等 | `Provider::Custom { api_url, releases_page }` | 自定义地址，JSON 按 GitHub 结构解析 |

```rust
use rgpui_extra::updater::{Config, Provider};

let mut config = Config::new("owner/repo", "demo");
config.provider = Provider::Gitee;
// 自托管 GitLab：Provider::GitLab { base_url: "https://git.example.com".into() }
```

Gitee 的 Release JSON 与 GitHub 同构；GitLab 的 `assets.links` / `released_at` 会自动转换为统一结构，下载链接优先取 `direct_asset_url`。版本比较、镜像回退、暂存复用逻辑与平台无关。

### 镜像中转

默认只直连当前平台的 API 与资产域名（镜像主要面向 GitHub）。开启 `use_mirrors` 后，按以下顺序尝试并去重：

1. `custom_mirrors` 中的自定义前缀
2. 内置 `DEFAULT_MIRRORS`（`ghfast.top`、`ghproxy.net`）
3. 直连（空串，永远兜底）

镜像以前缀形式套在原始 URL 外：`<mirror>/<original-url>`。

### rgpui UI 层（`ui` feature）

- `UpdateDialogStrings` / `UpdateDialogContent`：由使用方提供文案与版本信息，组件不内置语言或品牌文本。
- `render_update_dialog()`：返回可挂到渲染树的覆盖层元素；更新说明区限高可滚动。
- `UpdateChoice`：对话框按钮选择（下载 / 稍后 / 打开发布页）。
- `UpdateStatus` / `UpdatePhase`：纯数据的进度模型，使用方存进自己的实体并在进度回调中 `cx.notify()`。

### 使用 rgpui 开发版（Git 分支）
`rgpui-extra` 的 `rgpui` 依赖走 crates.io，版本要求 `>=1.8.3, <2`（Cargo 的 `1.8.3` 本身也是 caret 语义，已允许 1.9.x）。真正导致「用不了」的不是版本号，而是 **source 不同**：crates.io 的 `rgpui@1.8.3` 与 git 分支的 `rgpui@1.9.0` 在 Rust 里是两个不同的 crate，`AnyElement`、`Context<V>`、`Window` 等类型互不兼容。因此不需要复制/内置 `rgpui-extra` 源码，在使用方 workspace **根目录**统一 source 即可：

```toml
# 使用方 workspace 根 Cargo.toml（以 rutarget 为例）
[workspace.dependencies]
rgpui = { git = "https://github.com/launcher-rs/rgpui.git", branch = "feat/1.9.0" }
rgpui-extra = "0.2"

[patch.crates-io]
# 必须和上面的 git 源写成完全一致的 URL + branch（或两边同时改成同一个 rev）
rgpui = { git = "https://github.com/launcher-rs/rgpui.git", branch = "feat/1.9.0" }
```

```toml
# 使用方 GUI crate 的 Cargo.toml
rgpui = { workspace = true }
rgpui-extra = { workspace = true, features = ["ui"] }
```

验证：`cargo tree -i rgpui` 应只列出一条 `rgpui`，且来源与直接依赖完全相同。

注意：

- `[patch]` 只在 workspace 根 `Cargo.toml` 生效；写在成员 crate 里会被忽略。
- patch 的 git spec 要与直接依赖逐字一致：一边写 `branch`、另一边写 `rev` 会被视为两个 source，仍然产生两套类型。
- 被 patch 的版本必须满足 `>=1.8.3, <2`：开发版的 `Cargo.toml` 应保持 `version = "1.9.0"` 这类正式版本号；`1.9.0-alpha` 这类预发布号不会被普通版本区间匹配。
- 本地联调可把 `[patch.crates-io]` 临时改成 `rgpui = { path = "../rgpui/crates/rgpui" }`，同时把直接依赖也改成同一个 path。

### 安全边界

检测到下载落地默认不替换正在运行的程序、不自动重启。如需单文件替换 + 重启，可使用 `InstallOptions` / `spawn_install_helper`：它会在进程退出后用新 exe 覆盖旧 exe 并重启（Windows 上运行中的 exe 无法自覆盖，故需要独立 helper）。触发时机仍由使用方决定。

## 许可

Apache-2.0，见 [LICENSE-APACHE](LICENSE-APACHE)。
