# Chinese stroke and parts data

`strokes.js` holds the stroke data the app uses to draw and check Chinese characters: for each character in the word list (simplified and traditional forms), the stroke outlines (`strokes`) and their centre lines (`medians`). It defines one global, `DATA`, so the app can load it with a plain `<script>` tag.

A public copy of this folder is at https://github.com/mingming-app/stroke-data (folder `chinese/`).

## Levels

The files in this folder are for HSK 1's words. `hsk2/` holds the same four files (`strokes.js`, `parts.js`, `defs.js`, `audio.js`) for the words HSK 2 adds (December 2026): only what the HSK 1 files don't have, or have differently, from the same sources, with the same changes and under the same licences as described below. `hsk3/` and `hsk4/` hold the same for the words HSK 3 and HSK 4 add. Their recordings are in `audio/` with the others.

## Source

- **Make Me a Hanzi** by Shaunak Kishore: https://github.com/skishore/makemeahanzi
  Copyright 1999 Arphic Technology Co., Ltd., copyright 2016 Shaunak Kishore.
- Derived from the **Arphic PL KaitiM GB** and **Arphic PL KaitiM Big5** fonts, copyright 1999 Arphic Technology Co., Ltd.
- Taken from the **hanzi-writer-data** package, version 2.0.1, by David Chanin: https://github.com/chanind/hanzi-writer-data

## Licence

Arphic Public License. The full text is in `ARPHICPL.TXT` in this folder. You may copy, change and redistribute this data under its terms.

## Changes

Changed from hanzi-writer-data 2.0.1, first in November 2026:

- Only the characters in the app's word list are kept.
- Only the `strokes` and `medians` fields are kept. The `radStrokes` field is dropped.
- The per-character JSON files are combined into one JavaScript file.

The stroke shapes themselves are not changed. `tools/build-strokes.js` in the app's repository rebuilds the file from the package, so the change can be repeated exactly.

# Taiwan's strokes: strokes-trad.js

`strokes-trad.js` holds the traditional characters, and parts, that Taiwan writes another way than `strokes.js` has them: another number, order, direction or shape of the strokes. It defines `DATA_TRAD` (like `DATA`) and `PARTS_TRAD` (like `PARTS` in `parts.js`: which part each of these strokes belongs to).

- **Source:** AnimCJK's `graphicsZhHant.txt`, https://github.com/parsimonhi/animCJK (25 November 2026), copyright 2016-2026 FM&SH, derived from Make Me a Hanzi and the Arphic PL KaitiM GB and Big5 fonts, copyright 1999 Arphic Technology Co., Ltd.; and, for the few characters it lacks, `strokes.js`.
- **Licence:** Arphic Public License (`ARPHICPL.TXT`). `PARTS_TRAD`: GNU LGPL version 3 or later, as `parts.js`.
- **Changes** (December 2026): only the characters and parts in the app's word list that differ are kept, combined into one JavaScript file; about 40 are put together by hand from strokes of other characters, moved and scaled; strokes are put in the order and direction of Taiwan's Ministry of Education. `tools/build-strokes-trad.js` in the app's repository repeats all of it.

# Parts data

`parts.js` says how each character breaks down into its parts, one level at a time, for the app's Parts first choice and its parts animation. It defines two globals: `PARTS` (for each character: its parts, which part each stroke belongs to, and for a sound-meaning character, which part gives the meaning and which the sound) and `PART_INFO` (for each part: its meaning and pinyin, and for a side form such as 亻, the full character it stands for).

## Source

- **Make Me a Hanzi**'s `dictionary.txt`, commit bddc96d4: https://github.com/skishore/makemeahanzi
  It is derived from the Unihan database (copyright 1991-2009 Unicode, Inc.) and CJKlib. The Unicode notice is at the top of `LGPL.txt`.

## Licence

GNU Lesser General Public License, version 3 or later: `LGPL.txt` (which starts with the Unicode notice). The LGPL builds on the GNU General Public License, in `GPL.txt`.

## Changes

Changed from `dictionary.txt`, first in November 2026:

- Only the characters in the app's word list, and the parts they break into, are kept.
- Only the decomposition, the stroke-to-part matches, the first pinyin, the meaning (cut to its first sense) and, for sound-meaning characters, which part gives the meaning and which the sound, are kept, in a shorter form. The etymology hints are left out.
- A few pronunciations are corrected where the dictionary's first pinyin isn't the usual one for the character on its own: 卜 bǔ (not bo, its reading in 萝卜), 子 zǐ (not the suffix zi), 只 zhǐ (not zhī), 宀 mián (not gài), 卓 zhuó (not zhuō), and 丷 bā with the meaning "eight (八 on top)" (not ha, "kwukyel"); 臱, which has no meaning in the dictionary, is given "out of sight (old)", as are 侌 "cloudy (old)" and 氺 "water (at the bottom)" (shuǐ), and a typing error in 遊's meaning is corrected (changed December 2026).
- Side forms are marked with the full character they stand for, and each part is marked as learnable (it has stroke data) and as common (in the 3,500 common characters of the Table of General Standard Chinese Characters).

`tools/build-parts.js` in the app's repository rebuilds the file, so the change can be repeated exactly.

# Pronunciation recordings: audio/ and audio.js

`audio/` holds a recording for each word and learnable part the app teaches, as 64 kbit/s MP3 files; `audio.js` defines `AUDIO`, which maps each word's or part's characters (simplified and traditional) to its file name. A key "<characters>|<pinyin>" (觉|jiào) is another pronunciation of them, for a learner who keeps one of its meanings (see `defs.js` below): its recording, or its syllables in turn, separated by spaces.

## Sources

- **audio-cmn** by Hugo Lopez et al. (PLIDAM, INALCO): https://github.com/hugolpz/audio-cmn, 64k files. Licence: Creative Commons Attribution-ShareAlike (CC BY-SA), as audio-cmn states for both sets (https://creativecommons.org/licenses/by-sa/4.0/; the version of the original pack's licence is still to be confirmed from its readme, http://packs.shtooka.net/cmn-caen-tan/readme.txt, offline on 20 Nov 2026).
  - HSK words and characters read by **Yue Tan** (from the Shtooka project's cmn-caen-tan pack, recorded with Nicolas Vion's software).
  - Mandarin syllables in each tone ("syllabs v.2") read by **Chen Wang**.
- **Google Text-to-Speech** (Chirp 3 HD, voice Kore), December 2026: sixteen words neither set below or above has (超市, 大学生, 家人, 开车, 那儿, 男朋友, 你好, 女朋友, 手机, 说话, 星期天, 早上, 这儿, 做饭, 中学生, 没事), and for HSK 2 21 more (白色, 出国, 打车, 打开, 公交车, 黑色, 红色, 机票, 快要, 绿茶, 绿色, 门票, 奶茶, 男孩儿, 女孩儿, 上网, 网上, 洗手间, 小时候, 药店, 走路) and the particles 得, 地, 着, 过, 啊 and (HSK 1) 了 said with a neutral tone (`得-de5.mp3`…), and the syllable yāo (`yao1.mp3`: Chen Wang's was cut short, 28 December 2026); 那儿 and 这儿 were made again on 30 December 2026, as one syllable each (nàr, zhèr), without the gap they had; for HSK 3 45 more (班级, 搬家, 笔记本, 冰激凌, 冰箱, 除了, 大熊猫, 得分, 的话, 电子书, 短裤, 耳机, 方便面, 分开, 高铁, 工作日, 关机, 关注, 过节, 红绿灯, 检票, 姐妹, 开花, 开机, 矿泉水, 聊天儿, 路边, 男生, 难听, 女生, 身高, 受到, 收到, 外卖, 晚点, 网站, 卫生间, 相机, 小区, 信用卡, 休假, 银行卡, 邮件, 邮箱, 怎么办); and for HSK 4 164 more (爱心, 安检, 本科, 表格, 毕业生, 不便, 不光, 参赛, 查看, 查找, 乘坐, 车速, 车位, 出行, 此次, 词语, 错过, 大巴, 打工, 袋子, 大赛, 大厅, 打印, 打印机, 打折, 登机, 电动车, 电视剧, 点头, 低价, 底下, 低于, 动车, 短信, 堵车, 度假, 多样, 发送, 分为, 父母, 父女, 负责人, 父子, 感人, 高价, 高于, 各地, 各个, 歌声, 各位, 购物, 管理, 果汁, 好好, 好笑, 盒子, 红包, 环保, 换乘, 回复, 互联网, 获奖, 加快, 降温, 健身, 健身房, 交警, 叫作, 假日, 加上, 加油站, 基本上, 节假日, 结账, 景点, 景区, 聚餐, 举例, 考生, 快递, 零花钱, 零食, 零下, 留下, 毛衣, 美景, 美食, 面试, 密码, 目的地, 母女, 母子, 男士, 难忘, 能否, 年底, 皮鞋, 葡萄酒, 巧克力, 起到, 期末, 期中, 全球, 全身, 人数, 入住, 扫码, 上门, 少见, 身份证, 摄氏度, 使馆, 时间表, 实际上, 视频, 市区, 师生, 试题, 十字路口, 受不了, 收费, 售票员, 收听, 说明书, 硕士, 酸奶, 抬头, 提出, 提到, 体检, 停车, 停车场, 听力, 头痛, 推出, 外套, 晚安, 网购, 网页, 网友, 网址, 午餐, 线上, 线下, 现有, 小吃, 亚洲, 应聘, 用来, 用于, 游玩, 有着, 远离, 月饼, 再次, 暂停, 早餐, 着火, 之间, 纸巾, 转发, 转机, 自习, 最终), made for this app.
- **Lingua Libre** (https://lingualibre.org), on Wikimedia Commons: seven words audio-cmn lacks (北京, 不客气, 出租车, 打电话, 下雨, 中国, 哪儿), read by **CanonNi**, files "LL-Q9192 (cmn)-CanonNi-<word>.wav". Licence: CC0 (public domain).

## Changes

Changed from audio-cmn, first in November 2026:

- Only the recordings the app uses are kept, renamed: a word by its characters (朋友.mp3), a syllable by its pinyin and tone number (ai4.mp3).
- A single character or part read its usual way (the first reading pypinyin lists) plays its character recording by Yue Tan; one read another way, with no character recording (most parts), or whose character recording uses another reading (爪, recorded as zhuǎ; changed 21 November 2026) or sounds like another tone (哪, whose recording only falls, like nà; changed 24 December 2026) or whose recording is another pronunciation (还, recorded as huán, shown as hái; 24 December 2026; 弹, recorded as tán, for dàn, and 数, recorded as shǔ, for shù; 29 December 2026), plays the syllable of the app's pinyin; a neutral-tone one its character recording. (Changed 20 November 2026: before, every single character played its syllable.)
- A traditional character plays the same recording as its simplified form (認 as 认), as a part too; before, it played its syllable (changed December 2026).
- The syllable ren4 is cut short at the end, so a character read rèn with no recording of its own (刃) plays Yue Tan's recording of 认 instead (December 2026). In the same way guo4 is cut short, so 过 is played (過; 29 December 2026), liang4 is unclear, so 亮 is played (量), and there is no ju4, so 句 is (巨).

The Lingua Libre recordings are converted from WAV to the same MP3 format, with the silence at the start trimmed (the end kept whole, so soft endings aren't cut) and the loudness evened out.

`tools/build-audio.js` in the app's repository rebuilds the files, so the change can be repeated exactly.

# Meanings: defs.js

`defs.js` holds the meanings the app shows on each card, as chips the learner can keep. It defines one global, `DEFS`: for each word's or part's characters (simplified and traditional), its meanings in order.

## Source

- **CC-CEDICT** (https://cc-cedict.org), the community Chinese-English dictionary started by Paul Andrew Denisowski and maintained by MDBG (https://www.mdbg.net). The release of 13 December 2025, from the `cedict-json` npm package, version 1.3.20251213.

## Licence

Creative Commons Attribution-ShareAlike 4.0 International: `CC-BY-SA-4.0.txt` in this folder. The changed data is shared under the same licence.

## Changes

Changed from CC-CEDICT, first in December 2026:

- Only the words in the app's word list and the parts it teaches are kept (both a word's characters must match, so 和 doesn't pick up the variants 咊 or 龢), grouped by pronunciation: the pinyin the app shows first, then the dictionary's other pronunciations (觉 jué, then jiào), with their pinyin written in tone marks. Proper nouns (capitalised pinyin, 和 He2 "Japan") are left out next to an ordinary entry.
- Notes for specialists are left out: Taiwan readings, variant forms, "used in", "see also", surnames and radical descriptions; "(bound form)" labels are dropped; definitions are split at semicolons; explanations over 60 characters are left out.
- Classifiers ("CL:個|个[ge4]") are written "measure word: 個|个"; the app shows the form of the script being learned.
- `DEFS_TRAD`: fourteen parts that are another character when learning Traditional than the simplified word written the same (几 jī "small table", not 幾 "how many"; 里, 面, 干, 系, 厂, 广, 儿, in HSK 2 周, 离, and in HSK 4 困, 云, 咸, 并) have the pronunciation and meanings of the traditional character, shortened from CC-CEDICT; those of 儿, and the first of 干, follow the Kangxi radicals. Added 25 December 2026.
- A word's own meaning from the app's word list comes first. For some parts where CC-CEDICT's first meaning is a rare one (阳, 沙), a commoner one, written for the app, comes first (`FIRST` in the tool; 25 December 2026). A part with no entry but a radical description keeps its meaning from Make Me a Hanzi (see the parts data above).

`tools/build-defs.js` in the app's repository rebuilds the file, so the change can be repeated exactly.

# The whole dictionary: all/

`all/` holds every character there are strokes for, and the words written with them, for words outside the app's lists (December 2026). `all/c/000.js` to `3ff.js`: 9,574 characters, each in the file named by its code modulo 1,024, as `{d: strokes and medians, p: its parts (as PARTS), i: its meaning and pinyin as a part (as PART_INFO), m: its meanings (as DEFS), a: its recording (as AUDIO), t, tp, tm: Taiwan's strokes, their parts, and its meanings in Traditional, where they differ}`. `all/dict-1.js` and `dict-2.js`: 110,000 words, one per line: simplified|traditional (empty when the same)|pinyin with tone numbers (^ before a name)|meanings, and for a word of the app's lists |level|pinyin|recording.

The sources, licences and changes are those above for each kind of data: strokes under the Arphic Public License, parts under the GNU LGPL 3 or later, meanings and words under CC BY-SA 4.0. Changes for this folder: strokes are repackaged, not changed, except that in Taiwan's forms the grass top (艹) and 辶 of three strokes are replaced by those of four from 莫 and 過; explanations over 60 characters are shortened when a word has no other meaning; words with a character without strokes, and those longer than 8 characters, are left out. The order of the words follows how common they are in **jieba** 0.42.1's `dict.txt` (https://github.com/fxsjy/jieba, copyright 2013 Sun Junyi, MIT licence).

`tools/build-all.js` in the app's repository rebuilds the folder.
