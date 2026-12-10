# 本地修改记录（2026-12-08）

本文件记录本次会话中对 CreatorHub 本地实例所做的修改、配置和验证结果。凭据（license key、代理账密）不写入文档，仅保存在本机。

## 一、代码改动

| # | 文件 | 改动 |
|---|---|---|
| 1 | `app/browser/manager.py` | 新增 `_graceful_fingerprint_close()`：关闭指纹内核前先发 CDP `Browser.close`，避免授权会话名额残留；接入账号上下文、内核测试、临时 profile 三条关闭路径 |
| 2 | `app/browser/manager.py` | 新增 `license_session_guard()` + `_is_license_limited_target()`：使用 CloakBrowser 这类单会话内核时，全局串行化操作，避免并发抢 license 名额 |
| 3 | `app/browser/manager.py` | 改进 `format_browser_launch_error()`：只有版本确实是 150 才提示 Canvas 150 缺陷；其他版本显示真实 SIGSEGV/退出码，并从路径推断版本 |
| 4 | `app/browser/manager.py` | 指纹内核启动偶发 SIGSEGV 时，等待 profile 解锁后自动重试一次；`session limit` 不重试 |
| 5 | `app/engine/monitor.py` | `_operation_guard` 外层接入 `license_session_guard`，任务队列/采集/发布/登录等统一走这把锁 |
| 6 | `app/remix/compilers/ffmpeg_video.py` | 新增 `_FFMPEG_CAPS`：本机 ffmpeg 不支持 `-filter_complex_script` 时，自动回退到 `-filter_complex` 内联滤镜图 |
| 7 | `app/remix/compilers/ffmpeg_video.py` | 渲染失败时记录完整 ffmpeg 命令、stderr 和滤镜图；错误摘要优先识别 `unrecognized option` |
| 8 | `frontend/matrix/remix-studio.jsx` | AI 导演降级提示改为显示后端真实 `usage.reason`，不再一律写“上游模型响应超时” |
| 9 | `app/web/workbench.js` | 前端重新构建产物（`npm run build:ui`），包含第 8 条改动 |

## 二、本地启动配置

| # | 位置 | 内容 |
|---|---|---|
| 10 | `start-local.sh`（新增） | 一键启动脚本：读取 license key、设置 `HTTPS_PROXY/HTTP_PROXY=127.0.0.1:7897`、`NO_PROXY=127.0.0.1,localhost,::1`，再启动 CreatorHub |
| 11 | `.gitignore` | 加入 `start-local.sh`、`*.local.env`，避免本地密钥/代理配置误提交 |
| 12 | `~/.cloakbrowser/license.key` | 写入 CloakBrowser license key，权限 `600` |
| 13 | `.venv` | 安装 `cloakbrowser==0.8.0`、`playwright==1.65.3`、`cloakbrowser[geoip]`（geoip2 等） |
| 14 | `node_modules` | 为构建前端安装 npm 依赖（esbuild 等 48 个包） |

## 三、页面/运行时配置

| # | 位置 | 内容 |
|---|---|---|
| 15 | 浏览器内核 | 注册 CloakBrowser 内核 `fp-custom-6dfdc13b`，设为默认，测试通过 |
| 16 | 代理池 | 加入 6 个代理节点（CA / DE / FR / US），全部标记可连接 |
| 17 | AI 渠道 `open-design` | 「单次输出上限」从 `2048` 调到 `8192`；最多分析轮数保持 4，单次超时保持 45 秒 |
| 18 | 二创工程 | 测试生成 `media/remix/projects/1/final_9.mp4`（48MB）和若干测试分镜数据，属于运行数据，可删 |

## 四、验证结果

- 指纹内核「测试启动」通过，测试后 license seat `active=0`，无残留
- 连续两次内核测试后 seat 都立即归零，优雅关闭生效
- Facebook / TikTok 登录页可正常打开；X 需用美国节点（`207.152.74.185`），CA 节点在浏览器层仍会被 X 重置
- 二创渲染任务 #9 成功，输出 48MB MP4
- AI 导演在输出上限调到 8192 后不再降级：`output_tokens=4737`、耗时约 51 秒、正常生成 8 段分镜

## 五、没有改的东西

- 没有调大导演模型超时（仍是 120 秒上限），因为真正原因是输出 token 不够，不是超时
- 没有改 `config.yaml`
- 没有把 license key 或代理密码写进仓库文件

## 六、一键启动

```bash
cd /Users/excel/Documents/work/creatorhub/creatorhub && ./start-local.sh
```

启动后访问：<http://127.0.0.1:8000>

注意：本地 VPN 需要保持虚拟网卡模式，否则 X/Facebook/TikTok 登录页会连接失败。
