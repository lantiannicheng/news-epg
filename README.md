# 我的新闻频道节目单（EPG）

自动抓取公开 XMLTV 节目单源，按本仓库 `news_ids.m3u` 里的频道 `tvg-id` 过滤、合并、去重，
每小时生成一份只含自己频道的精简节目单，发布到固定地址，播放器订阅后自动更新。

## 节目单地址

```
https://github.com/<你的用户名>/<仓库名>/releases/download/latest/merged_epg.xml.gz
```

把这个地址填到播放器的 EPG / 节目单设置里，或直接写进 m3u 头部的 `url-tvg`。

## 怎么用

1. 编辑 `news_ids.m3u`：一个频道一行，保留 `tvg-id`（节目单靠它匹配），播放地址不需要写。
2. 第 2 行 `## url-tvg="..."` 是要抓取的节目单上游地址，逗号分隔，可自行增删。
3. 提交后 GitHub Actions 自动运行（每小时第 17 分钟），也可在 Actions 页面手动触发。

不设置任何 Secret 就能跑：默认读取本仓库的 `news_ids.m3u`。
想改成读别处的列表，可在 Settings → Secrets and variables → Actions 添加名为 `M3U_URL` 的 Secret。

## 文件说明

| 文件 | 作用 |
|---|---|
| `news_ids.m3u` | 频道清单 + 节目单上游地址（不含播放地址，可公开） |
| `scripts/epg.py` | 抓取、合并、过滤、输出节目单 |
| `.github/workflows/epg.yml` | 每小时定时运行并发布到 latest Release |
| `.github/workflows/keepalive.yml` | 30 天无活动时推空提交，防止定时任务被 GitHub 停用 |
| `.github/workflows/cleanup.yml` | 每天清理历史运行记录 |
| `NOTICE` | 署名与修改说明 |
| `LICENSE` | Apache License 2.0 |

## 可调参数

在 `.github/workflows/epg.yml` 里：

- `MAX_WORKERS`：并发下载线程数，默认 6
- `REQUEST_TIMEOUT`：单个源超时秒数，默认 60
- `cron`：默认 `"17 * * * *"`（每小时），嫌频繁可改成 `"17 */6 * * *"`（每 6 小时）

## 环境要求

- Python ≥ 3.10（workflow 使用 3.14）
- `curl-cffi >= 0.16.3`（见 `requirements.txt`）

## 署名与许可

本项目衍生自 [garyshare/epg_merge_filter](https://github.com/garyshare/epg_merge_filter)，
按 Apache License 2.0 授权，详见 `LICENSE` 与 `NOTICE`。
