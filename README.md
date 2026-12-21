# 古诗丹青 · 手机端古诗文 3D 交互作品集 (`gsdp`)

在线访问（开启 GitHub Pages 后）：`https://cegg04203-coder.github.io/gsdp/`

## 目录结构

```text
gsdp/
├── index.html                      # 手机竖屏友好深色国风导航首页（共 28 篇）
├── README.md                       # 项目说明与扩展指南
└── scenes/                         # 所有单文件 Three.js 3D 交互场景（共 28 篇）
    ├── lunyu_shierzhang.html       # 《〈论语〉十二章》
    ├── jingnv.html                 # 《诗经·邶风·静女》
    ├── wuyi.html                   # 《诗经·秦风·无衣》
    ├── shejiangcaifurong.html      # 《古诗十九首·涉江采芙蓉》
    ├── guiyuantianju1.html         # 陶渊明《归园田居（其一）》
    ├── nixinglunan4.html           # 鲍照《拟行路难（其四）》
    ├── shanjuqiuming.html          # 王维《山居秋暝》
    ├── kezhi.html                  # 杜甫《客至》
    ├── shuxiang.html               # 杜甫《蜀相》
    ├── denggao.html                # 杜甫《登高》
    ├── dengyueyanglou.html         # 杜甫《登岳阳楼》
    ├── liping_konghouyin.html      # 李贺《李凭箜篌引》
    ├── jinse.html                  # 李商隐《锦瑟》
    ├── pushaman_xiaoshan.html      # 温庭筠《菩萨蛮·小山重叠金明灭》
    ├── yumeiren.html               # 李煜《虞美人·春花秋月何时了》
    ├── guizhixiang_jinling.html    # 王安石《桂枝香·金陵怀古》
    ├── jiangchengzi_jimeng.html    # 苏轼《江城子·乙卯正月二十日夜记梦》
    ├── niannujiao_chibi.html       # 苏轼《念奴娇·赤壁怀古》
    ├── queqiaoxian.html            # 秦观《鹊桥仙（纤云弄巧）》
    ├── dengkuaige.html             # 黄庭坚《登快阁》
    ├── shengshengman.html          # 李清照《声声慢（寻寻觅觅）》
    ├── shufen.html                 # 陆游《书愤》
    ├── linan_chunyu.html           # 陆游《临安春雨初霁》
    ├── niannujiao_dongting.html    # 张孝祥《念奴娇·过洞庭》
    ├── pushaman_zaokoubi.html      # 辛弃疾《菩萨蛮·书江西造口壁》
    ├── yongyule_beiguting.html     # 辛弃疾《永遇乐·京口北固亭怀古》
    ├── changtingsongbie.html       # 王实甫《长亭送别·正宫·端正好》
    └── chaotianzi_yonglaba.html    # 王磐《朝天子·咏喇叭》
```

## 本次新增作品（1 篇）

- `scenes/lunyu_shierzhang.html` — [春秋] 孔子及弟子《〈论语〉十二章》

## 此前新增作品（1 篇）

- `scenes/guizhixiang_jinling.html` — [北宋] 王安石《桂枝香·金陵怀古》

## 此前新增作品（9 篇）

- `scenes/queqiaoxian.html` — [北宋] 秦观《鹊桥仙（纤云弄巧）》
- `scenes/linan_chunyu.html` — [南宋] 陆游《临安春雨初霁》
- `scenes/jiangchengzi_jimeng.html` — [北宋] 苏轼《江城子·乙卯正月二十日夜记梦》
- `scenes/shengshengman.html` — [宋] 李清照《声声慢（寻寻觅觅）》
- `scenes/liping_konghouyin.html` — [唐] 李贺《李凭箜篌引》
- `scenes/guiyuantianju1.html` — [东晋] 陶渊明《归园田居（其一）》
- `scenes/niannujiao_chibi.html` — [北宋] 苏轼《念奴娇·赤壁怀古》
- `scenes/niannujiao_dongting.html` — [南宋] 张孝祥《念奴娇·过洞庭》
- `scenes/yongyule_beiguting.html` — [南宋] 辛弃疾《永遇乐·京口北固亭怀古》

## 如何新增作品

1. 将新生成的单文件 HTML 放入 `scenes/` 文件夹。
2. 打开 `index.html`，在顶部 `SCENES_LIST` 数组中追加一条记录（并将 `ready` 设为 `true`）。
3. 提交并推送到 GitHub：
   ```bash
   git add .
   git commit -m "feat: add new 3D poetry scene"
   git push
   ```
