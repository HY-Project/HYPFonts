# HYP Fonts

**HY Project**의 폰트 저장소입니다. 공포 게임「과거의 추억」(Memories of the Past)을 위해 만든 글꼴, 게임「깜냥」(Kkamnyang)에 쓰는 옛한글 비트맵 글꼴, 인공어 정화어(Zhenkha'yu)의 글꼴을 배포합니다.

> **다운로드는 [Releases](https://github.com/HY-Project/HYPFonts/releases/latest)에서 받을 수 있습니다.**
> English description is [below](#english).

| 글꼴 | 파일 | 용도 |
|---|---|---|
| 화양 원명조 (HYPWonSerif) | `HYPWonSerif-Regular`, `HYPWonSerif-Bold` | 제목, 짧은 본문 |
| 화양 원명조 잔 (HYPWonSerif Zan) | `HYPWonSerif-ZanRegular`, `HYPWonSerif-ZanBold` | 제목, 연출 전용 |
| 화양 중세비트14 (HYPMidKoBit14) | `HYPMidKoBit14` | 옛한글, 게임「깜냥」의 글꼴 |
| 화양 정화비트14 (HYPZhenkhaBit14) | `HYPZhenkhaBit14` | 정화어와 한글을 함께 쓰는 도트 글꼴 |
| Zhenkha'yu Standard Sans (HYPZhenkhaStdSans) | `HYPZhenkhaStdSans-Regular`, `HYPZhenkhaStdSans-Bold` | 정화어 본문, 작은 글씨 |
| Zhenkha'yu Standard Serif (HYPZhenkhaStdSerif) | `HYPZhenkhaStdSerif-Regular`, `HYPZhenkhaStdSerif-Bold` | 정화어 본문, 제목 |
| Zhenkha'yu Handwritten (HYPZhenkhaHand) | `HYPZhenkhaHand-Regular` | 정화어 손글씨 |

모든 글꼴은 세 가지 형식으로 나옵니다. 윈도우와 맥에 설치해 쓸 때는 `.ttf`, 인쇄나 디자인 프로그램에서 쓸 때는 `.otf`, 웹 페이지에 넣을 때는 `.woff2`를 받으세요. `.woff2`는 `.otf`를 압축한 파일입니다.

## 화양? 그게 뭐야?

> 게임「과거의 추억」(Memories of the Past) 웹 데모 [플레이]: 준비 중

「과거의 추억」의 배경인 화양고등학교(花様高等学校)에서 따온 이름입니다. 게임의 한국어 연출에는 아래의 **화양 원명조 잔**이 쓰입니다.

## 폰트 소개

### 화양 원명조 (HYPWonSerif)

> 화양고등학교의 공포를, 글자로. [보러가기]: 준비 중

Google과 Adobe가 함께 만든 오픈소스 명조체 [Noto Serif KR(본명조)](https://fonts.google.com/noto/specimen/Noto+Serif+KR)을 바탕으로, 스크립트로 획의 윤곽을 깎고 찢어 공포 분위기를 살린 글꼴입니다. 글자 구조와 자간은 원본을 그대로 따르기 때문에 30px 안팎의 본문 크기에서도 읽힙니다.

### 화양 원명조 잔 (HYPWonSerif Zan)

화양 원명조보다 획을 훨씬 깊게 깎아 연출 전용으로 만든 글꼴입니다. 잔(殘)은 "남은 것, 부서진 것"이라는 뜻입니다.

**주의: 잔은 가독성을 일부러 포기한 글꼴입니다. 본문에는 쓰지 말고 제목과 연출에만 쓰세요.** 완성형 글자(화, 공, 포…) 안에서는 읽히지만, 자모 하나만 따로 쓰면(ㅜ, ㅓ…) 알아보기 어려울 수 있습니다.

### 화양 원명조와 잔의 공통 사양

- 한글 11,172자(현대 한글 완성형 전체)와 한글 자모
- 영문, 숫자, Noto Serif KR이 지원하는 한자·기호 (글꼴당 24,809 글리프)
- Regular(400), Bold(700) 두 굵기
- CFF 기반 OpenType(`.otf`)이 원본이고, `.ttf`는 곡선의 종류만 바꾼 것입니다.
- 커닝, 세로쓰기 대체 글리프 같은 OpenType 기능은 없습니다.

### 화양 중세비트14 (HYPMidKoBit14)

> HY Project의 도트 횡스크롤 플랫포머 게임 [「깜냥」(Kkamnyang)](https://github.com/HY-Project/Kkamnyang)에서 쓰는 글꼴입니다.

![화양 중세비트14로 쓴 훈민정음 언해와 용비어천가](images/midko-specimen.png)

Lee Minseo(quiple)의 비트맵 글꼴 [갈무리14](https://github.com/quiple/galmuri)에 옛한글을 더한 글꼴입니다. ㅿ, ㆁ, ㆆ, ㆍ 같은 옛 자모와 방점이 들어 있어 훈민정음 언해나 용비어천가 같은 15세기 글을 적을 수 있습니다.

- 현대 한글 11,172자, 옛한글 첫가끝 자모 전체(U+1100–11FF, U+A960–A97C, U+D7B0–D7FB), 방점(U+302E–302F)
- KS X 1001 한자 4,888자 전체. 갈무리14에 없던 한자는 [GNU Unifont](https://unifoundry.com/unifont/)의 글자를 크기에 맞게 고쳐 채웠습니다.
- Regular(400) 한 굵기, 모두 20,387자. 15px과 그 배수 크기에서 또렷합니다.
- 옛한글은 OpenType 조합 기능(`ccmp`, `ljmo`, `vjmo`, `tjmo`)을 지원하는 프로그램에서 모아쓰기로 보입니다.

### 화양 정화비트14 (HYPZhenkhaBit14)

![화양 정화비트14로 쓴 정화어와 한국어](images/zhenbit-specimen.png)

화양 중세비트14에 인공어 정화어를 적는 데 필요한 글자를 더한 비트맵 글꼴입니다. 한글과 옛한글이 그대로 들어 있어 정화어와 한국어를 한 글꼴로 적을 수 있습니다.

- 화양 중세비트14의 20,387자 전체와, 새로 더한 유이 문자·부호 124자, 한자 628자, 키릴 문자 등 모두 21,223자
- 더한 한자 가운데 신간자 96자는 부수를 새로 그려 조립하거나 직접 그렸고, 나머지는 GNU Unifont의 글자를 크기에 맞게 줄였습니다.
- Regular(400) 한 굵기. 15px과 그 배수 크기에서 또렷합니다. 가로쓰기용입니다.

### Zhenkha'yu Standard Sans, Zhenkha'yu Standard Serif (HYPZhenkhaStdSans, HYPZhenkhaStdSerif)

![Zhenkha'yu Standard Sans와 Serif 견본](images/zhenkha-specimen.png)

인공어 **정화어**(正話語, Zhenkha'yu)의 표준 글꼴입니다. 정화어는 한자어 어근을 신간자로, 어미와 외래어를 유이 문자(Yuiji)로 적습니다. 신간자는 중국 간화자와 일본 신자체의 중간 꼴이고, 유이 문자는 입과 혀의 모양과 공기의 흐름을 본뜬 자모입니다. [Noto Sans CJK와 Noto Serif CJK](https://github.com/notofonts/noto-cjk)를 바탕으로 만들었습니다.

- 유이 문자와 부호 124자. 사용자 정의 영역(U+F2A00–F2AFF)에 있어서 이 글꼴이 없으면 보이지 않습니다.
- 한자 3,178자. 다른 글꼴에 드문 신간자 30자는 부분을 조립해 만들었고, 그 가운데 유니코드에 없는 14자는 U+100000–10000D에 있습니다.
- 로마자, 키릴, 그리스 문자, 가나, 문장 부호까지 모두 4,809자. **한글은 들어 있지 않습니다.**
- Regular(400), Bold(700) 두 굵기. 가로쓰기와 세로쓰기를 모두 지원합니다.

### Zhenkha'yu Handwritten (HYPZhenkhaHand)

![Zhenkha'yu Handwritten 견본](images/zhenkha-hand-specimen.png)

정화어의 손글씨 글꼴입니다. 굵기가 일정한 펜글씨 [Zen Kurenaido](https://fonts.google.com/specimen/Zen+Kurenaido)를 바탕으로, 없는 글자를 같은 펜으로 써서 더했습니다.

- 유이 문자와 부호 124자, 신간자 1,594자 전체. 그 가운데 210자는 새로 조립했습니다.
- 모두 3,864자이고 Regular(400) 한 굵기입니다. **한글은 들어 있지 않습니다.**

## 설치

1. [Releases](https://github.com/HY-Project/HYPFonts/releases/latest)에서 `.otf`나 `.ttf` 파일을 받습니다. `.woff2`는 웹 페이지에 넣는 파일이라 설치하지 않습니다.
2. Windows: 파일을 오른쪽 클릭 → **설치** (모든 사용자용은 **모든 사용자용으로 설치**)
   macOS: 파일을 더블 클릭 → **서체 설치**
3. 프로그램의 글꼴 목록에서 글꼴을 고릅니다. 쓰는 언어에 따라 다음 이름으로 보입니다.

| 한국어 환경 | 영어 환경 |
|---|---|
| `화양 원명조`, `화양 원명조 잔` | `HYPWonSerif`, `HYPWonSerif Zan` |
| `화양 중세비트14` | `HYPMidKoBit14` |
| `화양 정화비트14` | `HYPZhenkhaBit14` |
| `Zhenkha'yu Standard Sans`, `Zhenkha'yu Standard Serif` | `HYPZhenkhaStdSans`, `HYPZhenkhaStdSerif` |
| `Zhenkha'yu Handwritten` | `HYPZhenkhaHand` |

> 같은 글꼴의 TTF와 OTF는 이름이 같습니다. 둘 가운데 하나만 설치하세요.

> **이전 버전(HWYWonSerif)을 설치했다면** 먼저 지우고 새 버전을 설치하세요. v1.001부터 이름이 `HWYWonSerif`에서 `HYPWonSerif`로 바뀌었기 때문에, 둘 다 설치하면 목록에 같은 글꼴이 두 번 나옵니다.

## 라이선스

[SIL Open Font License 1.1](OFL.txt). 개인·상업 용도 모두 자유롭게 쓰고, 문서·게임·앱에 넣어 배포할 수 있습니다. 글꼴 파일 자체를 판매할 수는 없고, 고쳐서 배포하려면 같은 OFL로 배포해야 합니다.

Copyright © 2026 HY Project

| 글꼴 | 원본 글꼴 |
|---|---|
| 화양 원명조, 화양 원명조 잔 | Noto Serif KR, © 2017-2024 Adobe (http://www.adobe.com/) |
| 화양 중세비트14, 화양 정화비트14 | 갈무리14, © 2019-2025 Lee Minseo(quiple). 보충 한자는 GNU Unifont, © 1998-2026 Roman Czyborra, Paul Hardy 외 |
| Zhenkha'yu Standard Sans | Noto Sans CJK, © 2014-2021 Adobe (http://www.adobe.com/) |
| Zhenkha'yu Standard Serif | Noto Serif CJK, © 2017-2024 Adobe (http://www.adobe.com/) |
| Zhenkha'yu Handwritten | Zen Kurenaido, © 2021 The Zen Kurenaido Project Authors |

## 변경 내역

### v1.003 (2027-01-01)

- 도트 글꼴 **화양 정화비트14**(`HYPZhenkhaBit14`)와 손글씨 글꼴 **Zhenkha'yu Handwritten**(`HYPZhenkhaHand`)을 더했습니다.
- Zhenkha'yu Standard Sans와 Serif에 **Bold**를 더했습니다.
- Zhenkha'yu Standard에 한자 63자를 더하고, 유이 문자의 자음을 한자 높이에 맞춰 올렸습니다.
- 모든 글꼴을 TTF, OTF, WOFF2로 냅니다. 화양 원명조의 OTF와 화양 중세비트14의 TTF는 v1.002와 같은 파일이고, 나머지 형식은 여기서 만들었습니다. 화양 중세비트14의 WOFF2는 OTF를 압축한 것으로 바꿨습니다.

### v1.002 (2026-12-24)

- 게임「깜냥」에서 쓰는 옛한글 비트맵 글꼴 **화양 중세비트14**(`HYPMidKoBit14`)를 더했습니다.
- 정화어 표준 글꼴 **Zhenkha'yu Standard Sans**(`HYPZhenkhaStdSans`)와 **Zhenkha'yu Standard Serif**(`HYPZhenkhaStdSerif`)를 더했습니다.
- 화양 원명조와 화양 원명조 잔은 v1.001과 같은 파일입니다.

### v1.001 (2026-11-30)

- 브랜드를 HWY Fonts에서 **HYP Fonts**로 바꿨습니다. 글꼴 이름은 `HWYWonSerif` → `HYPWonSerif`, 파일 이름도 같이 바뀌었습니다.
- 저작권자를 **HY Project**로 명시했습니다. (제작사 정보도 HY Project로 변경)
- Regular의 스타일 정보(OS/2 fsSelection)에 빠져 있던 Regular 표시를 고쳤습니다.
- 글자 모양은 v1.000과 같습니다.

### v1.000

- 화양 원명조 / 화양 원명조 잔 최초 제작 (HWYWonSerif)

---

## English

**HYP Fonts** is the font repository of **HY Project**. It has the typefaces made for the horror game *Memories of the Past* (「과거의 추억」), the Old Hangul bitmap font used in the game *Kkamnyang* (「깜냥」), and the typefaces of the constructed language Zhenkha'yu (정화어).

**Download the fonts from [Releases](https://github.com/HY-Project/HYPFonts/releases/latest).**

### Why "Hwayang"?

The name comes from Hwayang High School (花様高等学校), where *Memories of the Past* takes place. The game uses **HYPWonSerif Zan** for its Korean title and effect text.

### The fonts

Every font comes as `.ttf` (for installing on Windows and macOS), `.otf` (for print and design software) and `.woff2` (for web pages, compressed from the `.otf`).

- **HYPWonSerif (화양 원명조)**: Regular and Bold. Built from Google and Adobe's open-source [Noto Serif KR](https://fonts.google.com/noto/specimen/Noto+Serif+KR): a script cuts, scratches and splinters every outline into a horror display style. Letter structure and spacing stay the same as the original, so it is still readable at body-text sizes (about 30 px).
- **HYPWonSerif Zan (화양 원명조 잔)**: ZanRegular and ZanBold. Much deeper cuts, made only for display. *Zan* (殘) means "remnant" or "ruin". **Zan gives up legibility on purpose. Use it for titles and effects, not body text.**

Both HYPWonSerif families cover all 11,172 modern Hangul syllables, Hangul Jamo, Latin, digits, and the Hanja and symbols of Noto Serif KR (24,809 glyphs per font). The CFF-based `.otf` files are the originals and the `.ttf` files are converted from them. They have no OpenType features such as kerning.

- **HYPMidKoBit14 (화양 중세비트14)**: Regular. The typeface of [*Kkamnyang*](https://github.com/HY-Project/Kkamnyang) (「깜냥」), HY Project's pixel-art side-scrolling platformer. It is [Galmuri14](https://github.com/quiple/galmuri), a bitmap font by Lee Minseo (quiple), extended with Old Hangul: every conjoining jamo (U+1100–11FF, U+A960–A97C, U+D7B0–D7FB) and the tone marks U+302E–302F, so that 15th-century Korean texts can be typeset. It also has all 11,172 modern syllables and all 4,888 hanja of KS X 1001; the hanja that Galmuri14 lacks were adapted from [GNU Unifont](https://unifoundry.com/unifont/). It is sharpest at 15 px and its multiples. Old Hangul needs an application that supports the OpenType features `ccmp`, `ljmo`, `vjmo` and `tjmo`.
- **HYPZhenkhaBit14 (화양 정화비트14)**: Regular. HYPMidKoBit14 extended with everything needed to write Zhenkha'yu: 124 Yuiji characters, 628 more hanja and Cyrillic, 21,223 characters in all. It keeps all the Hangul and Old Hangul, so Zhenkha'yu and Korean can be set in one font. It is sharpest at 15 px and its multiples, and it is meant for horizontal writing.
- **Zhenkha'yu Standard Sans (HYPZhenkhaStdSans)** and **Zhenkha'yu Standard Serif (HYPZhenkhaStdSerif)**: Regular and Bold. The standard typefaces of the constructed language Zhenkha'yu, based on [Noto Sans CJK and Noto Serif CJK](https://github.com/notofonts/noto-cjk). Zhenkha'yu writes its Sino-Xenic roots in *Shinkanji*, forms between Chinese simplified characters and Japanese shinjitai, and its endings and loanwords in *Yuiji*, an alphabet that pictures the mouth, the tongue and the airflow. Yuiji (124 characters) is in the Private Use Area at U+F2A00–F2AFF, so it is only visible with these fonts. Fourteen Shinkanji that Unicode does not have are at U+100000–10000D. Each font has 4,809 characters, including 3,178 Hanja, Latin, Cyrillic, Greek and kana, but **no Hangul**. Horizontal and vertical writing are both supported.
- **Zhenkha'yu Handwritten (HYPZhenkhaHand)**: Regular. A handwritten typeface for Zhenkha'yu, based on [Zen Kurenaido](https://fonts.google.com/specimen/Zen+Kurenaido), with the missing characters written with the same pen. It has 3,864 characters, including all 124 Yuiji characters and all 1,594 Shinkanji, but **no Hangul**.

### Installing

Download the `.otf` or `.ttf` files from Releases and install them (Windows: right-click → *Install*; macOS: double-click → *Install Font*). The `.woff2` files are for web pages. The fonts show up as `HYPWonSerif`, `HYPWonSerif Zan`, `HYPMidKoBit14`, `HYPZhenkhaBit14`, `HYPZhenkhaStdSans`, `HYPZhenkhaStdSerif` and `HYPZhenkhaHand`, or as `화양 원명조`, `화양 원명조 잔`, `화양 중세비트14`, `화양 정화비트14`, `Zhenkha'yu Standard Sans`, `Zhenkha'yu Standard Serif` and `Zhenkha'yu Handwritten` on Korean systems. The TTF and OTF files of a font have the same name, so install only one of them. If you installed the old `HWYWonSerif` fonts, remove them first, because the family name changed in v1.001.

### License

[SIL Open Font License 1.1](OFL.txt). You can use the fonts freely, including commercially, and embed them in documents, games and apps. You cannot sell the font files on their own, and any modified version must also be released under the OFL.

Copyright © 2026 HY Project. HYPWonSerif is based on Noto Serif KR, © 2017-2024 Adobe (http://www.adobe.com/). HYPMidKoBit14 and HYPZhenkhaBit14 are based on Galmuri14, © 2019-2025 Lee Minseo (quiple), with hanja from GNU Unifont, © 1998-2026 Roman Czyborra, Paul Hardy et al. HYPZhenkhaStdSans is based on Noto Sans CJK, © 2014-2021 Adobe, and HYPZhenkhaStdSerif on Noto Serif CJK, © 2017-2024 Adobe. HYPZhenkhaHand is based on Zen Kurenaido, © 2021 The Zen Kurenaido Project Authors.
