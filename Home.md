# 项目说明
本项目是基于 [Mikan Project](https://mikanani.me/)、[qBittorrent](https://qbittorrent.org/) 的全自动追番整理下载工具。只需要在 [Mikan Project](https://mikanani.me/) 上订阅番剧，就可以全自动追番。此项目适配了本地部署并优化逻辑，在原版基础修改目录结构和刮削的部分规则, 自动清理未在蜜柑链接中的自动下载规则
- 番剧文件整理:
```
Bangumi
├── bangumi_A_title
│   ├── [Season 1][等一些其他番剧信息] # 示例 [Season 1][Lilith-Raws]Oshi no Ko[1080p][Baha][CHT]
│   │   ├── A S01E01.mp4
│   │   ├── A S01E02.mp4
│   │   ├── A S01E03.mp4
│   │   └── A S01E04.mp4
│   └── [Season 1][等一些其他番剧信息] # 示例 [Season 1][豌豆字幕组&风之圣殿字幕组&LoliHouse]Kimetsu no Yaiba[1080p][WebRip][简繁外挂字幕]
│       ├── A S02E01.mp4
│       ├── A S02E02.mp4
│       ├── A S02E03.mp4
│       └── A S02E04.mp4
├── bangumi_B_title
│   └─── [Season 1][等一些其他番剧信息]
```