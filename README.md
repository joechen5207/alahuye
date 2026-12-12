# 愿岁并谢，与长友兮 — 生日 H5 重建版

原豆包 H5（`4m5rv4d44d2k1.doubao.link/app/app_17kh522yngg`）的原样复刻静态站，
文案、逻辑、素材逐字保留，部署到自有域名 **alahuye.com**，解决分享链接乱码问题。

## 文件结构

```
h5-rebuild/
├── index.html        # 单页应用（内联 CSS/JS，含百度统计埋点）
├── CNAME             # GitHub Pages 自定义域名（alahuye.com）
└── assets/
    ├── film.mp4          # 主片（78s）
    ├── intro_chat.mp4    # 片头微信聊天动画（10s）
    ├── poster.jpg        # 主片封面图（重建新增，取自主片 70s 帧）
    ├── bgm.m4a           # This Is the Age（密码门/A NOTE/主菜单）
    ├── gallery_bgm.m4a   # 摄影展口哨（收礼人原声）
    ├── lock_bgm.m4a      # 锁定页 Vienna 剪辑循环 60.6s，约9s钢琴前奏后进人声（首次点按2.5s缓淡入，右下角喇叭全局静音）
    ├── egg.m4a           # 摄影展彩蛋语音
    ├── egg2.m4a          # 视频厅彩蛋语音一
    ├── egg3.m4a          # 视频厅彩蛋语音二（跑调歌整蛊）
    ├── letter.m4a        # 贺信展开演唱
    ├── sticker.png       # 青蛙表情贴纸（兼 favicon）
    ├── gal1.jpg … gal31.jpg  # 摄影展 31 张照片
    └── fonts/
        ├── fusion-pixel.woff2     # 缝合像素字体（子集化，UI 中文；OFL 授权见 FusionPixel-OFL.txt）
        ├── noto-serif-sc-900.woff2 # 思源宋体 900（仅主菜单标题 9 字子集；OFL 授权见 NotoSerifSC-OFL.txt）
        ├── zcool-kuaile.ttf      # 站酷快乐体（贺信正文）
        └── press-start-2p.ttf    # 像素英文字体
```

全部资源相对路径引用（`assets/...`），可部署到任意静态托管的根目录或子目录。

## 保留的原版行为

- 锁定页：倒计时到 **2027-01-18 00:00（Asia/Shanghai）**自动解锁；
  连点「心急吃不了热豆腐」句 5 下出自测密码框，输入自测密码进第二层，再输解锁密码；
  两处密码均以加盐 SHA-256 哈希存储、源码无明文（密码值见本地记录，不写入本仓库），
  自测入口的计数逻辑做了轻度混淆（无意义命名、阈值拆分）；
  输错四级递进嘲讽文案原样保留。
- A NOTE 页 → 主菜单双路径（看个展吧 / 妄揣圣意）。
- 摄影展 HIS SHOTS：路线图 5 章原编号分组、第 32 章「你想拍什么？」、
  看看全部 31 张、上一站/下一站、顶部「!」彩蛋语音、BGM 进展播放且彩蛋/贺信时暂停避让、
  Fotografiska 尾巴文案。
- 耳机分支（文案随路径变化）→ START → 片头 → 主片（FOR YOU · 01.18）→
  播完弹窗「祝阿拉宝贝沪爷生日快乐」。
- 彩蛋链：等彩蛋吗 → 真没彩蛋了 → 恭喜找到彩蛋（egg2）→ 唱歌双分支
  （否：恶言恶语文案；是：egg3 声波卡）→ 两厅都逛完才出信封。
- 贺信全文逐字 + letter.m4a → 彩蛋找完了 → 真结尾像素蛋糕 + 西班牙语 → 再次浏览闭环。
- 百度统计埋点保留原代码（hm.js，同一统计 ID），事件分类 `birthday` 不变。

## 修复的 bug（与原版的差异）

1. **主片黑屏**：原版片头 `ended` 不触发时主片永不切换。
   修复：片头加超时兜底（片头时长 + 2 秒强制切换）、`error` 事件切换、
   片头播放被拒 1.5 秒后切换；主片加封面图（poster）与明确的圆形播放按钮
   （自动播放被拒时显示）；播放器下方加「视频打不开？点这里继续」兜底入口，
   直达播完弹窗，不卡死在 FOR YOU 页。
2. **彩蛋语音无声循环**：egg2/egg3 播放被拒、出错或卡住时，
   按音频时长 + 2 秒超时自动推进到下一步，不再声波卡无限循环。
3. 剔除豆包运行时脚本（Slardar/Tea/MiaodaRuntime/评论 iframe）与
   `data-inspector-id` 属性；分享卡片 og:image 改为
   `https://alahuye.com/assets/poster.jpg`，favicon 改为本地 sticker.png。
4. 图片加 `loading="lazy"`；视频加 `webkit-playsinline` / `x5-playsinline`
   （微信内置浏览器内联播放）。
5. 字体文件：原站 `assets/fonts/*.ttf` 抓取时为 404（原版实际走系统字体回退），
   重建版从 Google Fonts 官方仓库补齐同名两款字体，视觉与原设计意图一致。

除以上外，文案一字未改。

## 部署

### GitHub Pages（推荐，仓库已备 CNAME）

1. 把本目录全部文件推到 GitHub 仓库根目录（或 `gh-pages` 分支）。
2. 仓库 Settings → Pages → Source 选对应分支，Custom domain 填 `alahuye.com`，
   勾选 Enforce HTTPS。
3. 域名 DNS 添加记录（二选一）：
   - A 记录 ×4：`185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`
   - 或 CNAME 记录：`@` / `www` → `<用户名>.github.io`
4. 注意：`film.mp4` 约 39 MB，GitHub 单文件上限 100 MB，可正常推送；
   仓库总体积约 48 MB，无压力。

### Cloudflare Pages

1. Cloudflare 控制台 → Workers & Pages → Create → Pages → 上传本目录
   （或连接 GitHub 仓库，构建命令留空，输出目录填根目录）。
2. 项目 Settings → Custom domains 添加 `alahuye.com`，按提示在 DNS 里加 CNAME。
3. 单文件上限 25 MB：`film.mp4`（39 MB）超限，需先压缩或改走 R2/外部直链；
   若走 Cloudflare，建议先把主片压到 25 MB 以内（720p 约 20 MB）。

### 本地预览

```bash
cd h5-rebuild && python3 -m http.server 8137
# 打开 http://127.0.0.1:8137/ （锁定页连点标题 5 下 → 自测密码 → 解锁密码进入）
```

## 自测记录（2026-12-12）

本地静态服务器 + jsdom DOM 流程测试，全部通过：

- 锁定页与倒计时、连点 5 下自测入口、自测密码 → 密码门、输错嘲讽、解锁密码 → A NOTE → 主菜单；
- 摄影展路径（看看全部、图片懒加载）→ 耳机分支（没戴弹窗）→ START → 片头 → 主片；
- 主片播完 → ov1 → ov2 → ov3 → ov4（egg2）→ ov5 → egg3 → ov7 → 贺信（双厅集齐）→
  信封展开 → ov9 → 回封面完成态；
- 妄揣圣意直达路径、耳机「戴了」分支；
- 故障注入：片头 `error` 自动切主片（不黑屏）、「视频打不开」兜底直达 ov1、
  egg2/egg3 播放被拒自动推进、未逛摄影展时彩蛋终点正确分流 ov9。

### 保险型优化（2026-12-12，用户批准第 1/2/4/7 条）

- 进度保存：localStorage `alahuye_progress_v1` 记录解锁/密码/当前视图与弹窗/双厅/彩蛋/贺信/完成态，
  刷新恢复原阶段（播片中途刷新回 START；贺信已展开则恢复展开、首次点按补播清唱）；
  `?reset=1` 清除进度并自动去掉参数。埋点 `progress_restore`。
- 视频预加载：进摄影展停留 2.5s 后 `film.preload='auto'` 后台缓冲主片（省流量/2G 跳过，只做一次），
  锁定页不下载。埋点 `film_preload`。
- 倒计时校时：同源 HEAD 读 Date 头估算设备时钟偏差（偏差 >30 天视为不可信忽略），
  解锁判定用校准时间；设备时钟偏快提前放行时校准后回到锁定页。埋点 `clock_calibrate`（秒）。
- 贺信音量：letter.m4a 实测 -13.8 LUFS/峰值 -0.4dB（彩蛋语音约 -21 LUFS，展厅 BGM -9.5 LUFS 开信时暂停），
  页面增益 0.6（-4.4dB → 约 -18.2 LUFS）+ 1.2s 淡入，Web Audio 增益实现（iOS volume 不可调），原文件未动。
- 验证：无头 Chrome 159 全路径 + 刷新恢复（gate/展厅/彩蛋 ov2/贺信/结尾）+ reset + 四视口零溢出，25/25 通过。
