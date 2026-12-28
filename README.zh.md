# 音箱调音器（中文版 Speaker Tuner）

用手机麦克风测量音箱/车舱频响，直接给出可填进 **车载主机 EQ**、**Spotify 均衡器** 或 **Equalizer APO** 的数值。

本项目是 [BlaBla-03/speaker-tuner](https://github.com/BlaBla-03/speaker-tuner) 的简体中文界面版：只翻译界面与提示文案，DSP 算法、测量流程、数据结构均未改动。

## iPhone 上使用

1. 用 Safari 打开部署地址（GitHub Pages 的 HTTPS 地址）。
2. 分享 → **添加到主屏幕**，之后可离线使用。
3. 测量页选「这台手机」，音量先小后大，让电平表进绿区；测 3–5 次取平均。
4. EQ 页 →「车载」，选 10 段/7 段/5 段/低中高，按显示数值填进车机 EQ。

## 注意事项

- iOS Safari 的麦克风必须 HTTPS（GitHub Pages 满足）。
- iPhone 内置麦约 50 Hz–14 kHz 可信，两端 App 会自动保守处理。
- 关掉静音模式；蓝牙连接时开麦可能切到通话音质，能用有线 CarPlay/音频线更好。
- EQ 只修音色，修不了失真。

## 本地预览

```bash
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080
# iPhone 需同一局域网 + HTTPS 才能用麦克风
```

## 许可与来源

界面翻译基于原项目；原仓库未附许可证文件，转载/再分发前请先与原作者确认。
