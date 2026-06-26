# 羊了个羊 🐑

经典堆叠消除网页小游戏，基于原版「羊了个羊」玩法复刻。

## 在线体验

👉 [点击试玩](https://mrifox.github.io/yanglegeyang/)

## 游戏特色

- 3 个精心设计的关卡，难度递增
- 道具系统：撤销、洗牌、移出
- 技能系统：透视剩余牌统计
- 排行榜与个人最佳记录
- 多用户切换，支持自定义头像
- 全 Canvas 动画与 Web Audio 音效
- 纯前端实现，无需后端，数据存储在 localStorage

## 玩法说明

1. 点击牌面放入底部槽位
2. 凑齐 **3 张相同** 自动消除
3. 槽位满 **7 张** 则失败
4. 倒计时结束也会失败
5. 通关奖励 **100 积分**，可用于兑换道具和技能

## 文件说明

| 文件 | 说明 |
|------|------|
| `index.html` | 最新版（v1.010） |
| `ylgy.html` ~ `ylgy10.html` | 历史迭代版本 |
| `code.html` / `1.html` | 早期草稿 |

## 技术栈

- 纯 HTML + CSS + JavaScript，无任何外部依赖
- Web Audio API 合成音效
- Canvas 实现彩纸动画
- localStorage 本地持久化
- requestAnimationFrame 驱动计时器

## License

MIT
