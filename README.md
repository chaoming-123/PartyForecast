# PartyForecast · 小队血量预测

适用橙卫月 API 15，当前版本 1.6.0.0。插件尚未完成游戏内验证。

在 /xlsettings 的实验性功能中添加以下第三方插件库，保存后在 /xlplugins 搜索“小队血量预测”。

~~~text
https://raw.githubusercontent.com/chaoming-123/PartyForecast/main/repo.json
~~~

使用 /pfhp 调整设置，/pfhp test 预览。可选择依附原生小队或显示独立小队。取消锁定后可拖动锚点。绿段表示预计治疗，伤害默认提前 15 秒显示橙色，最后 3 秒转红。「预警」页可调整时间，也可选择在副本外且未战斗时隐藏。

竖向时间轴从上向下倒数。带 ~ 的时间来自海德林普通开场或同一来源三次间隔相近的命中。实际读条优先，离战清空。

「估算」页可开启职业减伤、增疗和暴击修正。仅本人读取面板属性，队友按状态和样本估算。部分技能和副本机制尚未覆盖。

AOE 表示当前位置处于已识别的伤害范围内。AOE ~ 表示没有匹配样本，默认以最大体力的 20% 为基准粗估。把「缺样本估伤」设为 0 可只提示。BM ! 是可选的 BossMod 本人位置风险提示，不额外计入伤害。

## 任务回顾与本地样本

在 /pfhp 中开启「任务回顾学习」，播放兼容的回放时保持小队列表可见。退出回放或卸载插件时，采集结果保存到本机插件配置目录的 ReplayHits.json。回放采集仍待游戏内验证。

如有自己的 LocalData.json，可放入卫月插件配置目录 pluginConfigs/PartyForecast，输入 /pfhp reload 加载。样本可为血条提供分职责估值，为时间轴提供机制标签。公开安装包仅包含插件和清单，不含个人数据或离线导入工具，插件不会自动访问 FF Logs。

[下载插件安装包](https://raw.githubusercontent.com/chaoming-123/PartyForecast/main/PartyForecast-1.6.0.0.zip)

SHA-256　9A735EA03D2B978919E64942119283B95903522B4743B797B1CF545BE851A259
