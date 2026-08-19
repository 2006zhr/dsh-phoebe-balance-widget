# DSH 菲比啾比余额挂件(Phoebe Chubby Balance Widget)

DeepSeek Harness(DSH)桌面端右下角的常驻余额挂件:Q 版菲比形象 + DeepSeek API 余额 + 每次任务完成时播放"菲比啾比~"提示音。

基于 [MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget)(小鲸鱼余额挂件)二改而来,其余功能全部保留。

![预览](phoebe.png)

## 特性

### 保留自原版
- 🐋 常驻自启:随 DSH 界面每次打开自动出现(静态宿主插件 + profile 补丁)
- 💰 余额:60 秒自动刷新 + 点击手动刷新;余额变化时数字滚动动画;瞬时网络抖动自动沿用最近余额不报错
- 🖱️ 拖拽 + 四边四分之一吸附(左/右/上/下,角落可组合)
- 🔄 左吸附时整体水平镜像翻转(文字同步反向、带动画)
- 🧸 按压 Q 弹玩偶效果(按压时底部坐标不变)
- 🎚️ 悬停显示大小调节按钮(0.6–1.4 倍,尺寸记忆)
- 📐 随浏览器窗口自动缩放;文字位置/字号与图片联动

### 新增
- 💛 Q 版菲比形象:气泡保留原版样式,角色替换为全网爆火的 Q 版菲比(开心举手)
- 🔊 **"菲比啾比"提示音**:每次 DSH 任务完成(根 Agent 由运行回到空闲)时,随机播放 8 段"菲比啾比"音效之一
- 🔔 播放时挂件会 Q 弹一下,给视觉反馈
- 🔇 悬停时最右侧的 🔊/🔇 按钮可开关提示音(状态持久化;从关闭切到开启时立即试播一声)

## 实现方式

- 宿主插件监听 Cordis 事件 `agent/status`(仅根 Agent,`running → idle` 视为一次任务完成)
- 通过 SSE(`/dsh-whale/events`)把 `play` 事件推给页面
- 页面端 `EventSource` 收到事件后播放随机音效;首次用户交互时自动解锁浏览器音频策略

## 安装

### 方式 A:交给你的 AI(推荐)

把整个仓库放进 DSH 工作区,然后对 AI 说:

> 请把工作区里的 `whale-balance.mjs`、`phoebe.png` 和 `phoebe_chubby_*.mp3` 复制到 DSH 的 profile 目录(桌面端为 `$DSH_HOME/profiles/desktop/`,`dsh web` 为 `$DSH_HOME/profiles/web/`),并把 `cordis.patch.example.yml` 里的 insert 行合并进同目录的 `cordis.patch.yml`。桌面端需要完全退出并重新打开 DSH Desktop 后生效;之后 curl 验证 `/dsh-whale/image.png`、`/dsh-whale/balance.json` 返回 200。

### 方式 B:手动

1. 确认 DSH 凭据已配置 `DEEPSEEK_API_KEY`(环境变量或 `$DSH_HOME/.credentials.yaml`)。
2. 把 `whale-balance.mjs`、`phoebe.png`、`phoebe_chubby_0.mp3` ~ `phoebe_chubby_7.mp3` 复制进 profile 目录(桌面端 `profiles/desktop/`,`dsh web` 为 `profiles/web/`)。
3. 编辑同目录 `cordis.patch.yml`,追加:
   ```yaml
   - insert:
       - id: whale-balance-widget
         name: ./whale-balance.mjs?v=2
   ```
4. 完全重启 DSH(桌面端需从托盘彻底退出再打开)。
5. 打开界面,右下角出现 Q 版菲比挂件;任务完成即播放"菲比啾比~"。

## 验证

```bash
curl http://127.0.0.1:<端口>/dsh-whale/image.png      # 200 image/png
curl http://127.0.0.1:<端口>/dsh-whale/balance.json    # 200 {"ok":true,...}
curl -N http://127.0.0.1:<端口>/dsh-whale/events       # text/event-stream
```

## 更新

替换 `whale-balance.mjs` 后,把补丁行的 `?v=` 数字 +1,重启应用。

## 文件清单

| 文件 | 说明 |
|---|---|
| `whale-balance.mjs` | 挂件插件本体(宿主侧,含路由、SSE、页面脚本注入) |
| `phoebe.png` | Q 版菲比挂件图(1026×1026,含头顶气泡) |
| `phoebe_chubby_0.mp3` ~ `phoebe_chubby_7.mp3` | 8 段"菲比啾比"提示音 |
| `cordis.patch.example.yml` | profile 补丁模板 |

## 致谢与版权

- 原版小鲸鱼余额挂件:[MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget)(仓库未附带许可证,本二改仅作学习交流;若原作者要求,请联系删除)
- "菲比啾比"音效素材:[Genius-Society/phoebe_chubby](https://github.com/Genius-Society/phoebe_chubby)(CC-BY-NC-SA 4.0)
- Q 版菲比表情:全网爆火表情包(韩国画师 Binci 绘制;角色版权归库洛游戏 © KURO GAMES)

本仓库代码部分按 MIT 许可发布;图片与音频素材的版权归原权利人所有,仅限学习、交流与非商业用途。详见 [CREDITS.md](CREDITS.md)。
