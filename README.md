# Films Search · 电影截图检索

把片名、台词或记得的画面告诉 Codex，`films-search` 会帮你查找电影、剧集和动画截图，给出来源链接，并说明每张图为什么符合你的描述。

[下载安装包](https://github.com/leelily0907-cyber/films-search/archive/refs/heads/main.zip) · [安装方法](#安装方法) · [搜索提示词](#搜索提示词) · [14 个素材网站](#14-个素材网站)

## 用《银翼杀手2049》试一次

我把平时找电影截图常用的 14 个网站整理成了这个 Skill。做电影拼图时，我通常先想好每组图的颜色，再找能放在一起的镜头。这次我给了 Codex 这样的要求。

```text
$films-search 帮我找《银翼杀手2049》的 9 张电影截图。
橙色沙尘、雨夜霓虹、金色光影各 3 张，每张附上出处。
```

下面是从 [FilmGrab 的影片图集](https://film-grab.com/2019/05/24/blade-runner-2049/) 里选出的 9 张。点击画面名称，就能打开对应的截图。

| 画面主题 | 第一张 | 第二张 | 第三张 |
| --- | --- | --- | --- |
| 橙色沙尘 | [荒城与废车](https://film-grab.com/wp-content/uploads/photo-gallery/bladerunner041.jpg?bwg=1551282394) | [沙尘中的剪影](https://film-grab.com/wp-content/uploads/photo-gallery/bladerunner042.jpg?bwg=1551282394) | [两尊巨像之间](https://film-grab.com/wp-content/uploads/photo-gallery/bladerunner043.jpg?bwg=1551282394) |
| 雨夜霓虹 | [雨夜街头](https://film-grab.com/wp-content/uploads/photo-gallery/bladerunner009.jpg?bwg=1551282394) | [Joi 低头看向 K](https://film-grab.com/wp-content/uploads/photo-gallery/bladerunner055.jpg?bwg=1551282394) | [伸出的手指](https://film-grab.com/wp-content/uploads/photo-gallery/bladerunner056.jpg?bwg=1551282394) |
| 金色光影 | [金色大厅](https://film-grab.com/wp-content/uploads/photo-gallery/bladerunner017.jpg?bwg=1551282394) | [走廊里的条纹光](https://film-grab.com/wp-content/uploads/photo-gallery/bladerunner018.jpg?bwg=1551282394) | [逆光侧脸](https://film-grab.com/wp-content/uploads/photo-gallery/bladerunner020.jpg?bwg=1551282394) |

我最喜欢橙色那组的最后一张。第一眼看到的是两尊巨像，再往中间看，才发现那里还走着一个人。想找类似构图，可以接着问「再找 5 张人物在画面里占比很小、两侧有巨大建筑的远景，不限影片」。

## 安装方法

### 在 Codex 里一键安装

复制下面这段话，直接发给能联网的 Codex。

```text
请用 $skill-installer 安装 https://github.com/leelily0907-cyber/films-search
Skill 位于仓库根目录（--path .），安装名为 films-search（--name films-search）。
安装后请检查 SKILL.md 和 agents/openai.yaml 是否齐全。
```

### 手动安装

1. [下载 ZIP](https://github.com/leelily0907-cyber/films-search/archive/refs/heads/main.zip)，或在仓库首页选择 **Code → Download ZIP**。
2. 解压，找到直接包含 `SKILL.md` 和 `agents` 的文件夹，将它改名为 `films-search`。
3. 把整个文件夹放到下表对应的位置。若已设置 `CODEX_HOME`，请放进该目录下的 `skills` 文件夹。

| 系统 | 安装后应该能找到的文件 |
| --- | --- |
| Windows | `%USERPROFILE%\.codex\skills\films-search\SKILL.md` |
| macOS / Linux | `~/.codex/skills/films-search/SKILL.md` |

安装后新开一个 Codex 对话，输入 `$films-search` 试试。如果没有出现，先检查是否多套了一层 `films-search-main` 文件夹，再重启 Codex。

## 搜索提示词

**找一场戏里的连续动作**

```text
$films-search 找《卡罗尔》（2015）里买圣诞树的那场戏。
按剧情顺序找卡罗尔回头、特芮丝举起相机、放下相机这三个镜头。
只要正片截图，每张附上能定位到画面的链接。
```

**给摄影情绪板找参考**

```text
$films-search 找 6 张隔着车窗拍人的电影截图，至少来自 3 部电影。
希望能同时看见人物的眼睛和玻璃上的街灯倒影。按冷暖色调分组。
```

**只记得一句台词**

```text
$films-search 我只记得一句 “You look lonely.”
帮我确认电影和场景，找这句对白前后的两个镜头。
如果只有字幕记录，请把它单独列为线索。
```

## 14 个素材网站

根据画面需求选择合适的来源。部分网站需要登录或订阅，能否找到具体镜头取决于收录和访问情况。

| 网站 | 适合找什么 |
| --- | --- |
| [FilmGrab](https://film-grab.com) | 按导演、摄影师或年代找代表性构图 |
| [Shot.Cafe](https://shot.cafe) | 色调、景别和光源方向 |
| [Screenmusings](https://screenmusings.org) | 同一场戏的机位变化 |
| [Movie-Screencaps](https://movie-screencaps.com) | 人物表情、道具与动作细节 |
| [Animation Screencaps](https://animationscreencaps.com) | 动画场景与配色 |
| [FanCaps](https://fancaps.net) | 电影、剧集和动漫的角色特写 |
| [MovieStillsDB](https://www.moviestillsdb.com) | 宣传剧照、海报与幕后照 |
| [豆瓣电影](https://movie.douban.com) | 华语影片剧照和海报 |
| [33台词](https://33.agilestudio.cn) | 用对白反查影视作品 |
| [找台词](https://zhaotaici.cn) | 台词出处与字幕画面 |
| [Film Vibes](https://filmvibes.io) | 电影、广告和 MV 的氛围参考 |
| [Flim.ai](https://flim.ai) | 按场景描述寻找画面 |
| [Frame Set](https://frameset.app) | 运镜和商业影像参考 |
| [ShotDeck](https://shotdeck.com) | 焦段、光影与摄影风格 |

## 电影素材与版权

本 Skill 可免费下载。仓库提供检索方法和来源链接，不打包分发电影截图。影片、剧照和海报的版权归各自权利人所有。

下载 Skill 不包含对电影素材的使用授权。公开发布、转载或商用前，请查看来源网站的使用条款，按需取得授权并标注出处。
