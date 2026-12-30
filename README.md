# PartyForecast · 小队血量预测

适用橙卫月 API 15，当前版本 1.4.0.0。插件尚未完成游戏内验证。

在 /xlsettings 的实验性功能中添加以下第三方插件库，保存后在 /xlplugins 搜索“小队血量预测”。

~~~text
https://raw.githubusercontent.com/chaoming-123/PartyForecast/main/repo.json
~~~

使用 /pfhp 调整设置，/pfhp test 预览。可选择依附原生小队或显示独立小队。取消锁定后可拖动锚点，调整完成后重新锁定。绿段表示预计治疗，红段表示预计伤害。支持透明时间轴、持续治疗剩余总量和铃估算。

竖向时间轴从上向下倒数。读条来自当前敌人，预计来自海德林普通开场或同一来源三次间隔相近的命中。最后 3 秒变红。离战清空，未知机制不会提前列出。可单独关闭预计提示、调节位置和高度。
海德林歼灭战的两种光辉和两种坦克伤害提供初始估值。其他未知伤害需要先学习，估值可能随目标、减伤和站位变化。

## 任务回顾与本地样本

在 /pfhp 中开启「任务回顾学习」，播放兼容的回放时保持小队列表可见。退出回放或卸载插件时，采集结果保存到本机插件配置目录的 ReplayHits.json。回放采集仍待游戏内验证。

如有自己的 LocalData.json，可放入卫月插件配置目录 pluginConfigs/PartyForecast，输入 /pfhp reload 加载。样本可为血条提供分职责估值，为时间轴提供机制标签。公开安装包仅包含插件和清单，不含个人数据或离线导入工具，插件不会自动访问 FF Logs。

[下载插件安装包](https://raw.githubusercontent.com/chaoming-123/PartyForecast/main/PartyForecast-1.4.0.0.zip)

SHA-256　FD96B76617BF3E3931422EEB842BC7D2D56802FCDF6B4F62E02A5E6EBF75090A
