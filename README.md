# HYP Fonts

**HY Project**의 폰트 저장소입니다. 공포 게임「과거의 추억」(Memories of the Past)을 위해 만든 글꼴을 배포합니다.

> **다운로드는 [Releases](https://github.com/HY-Project/HYPFonts/releases/latest)에서 받을 수 있습니다.**
> English description is [below](#english).

| 글꼴 | 파일 | 용도 |
|---|---|---|
| 화양 원명조 (HYPWonSerif) | `HYPWonSerif-Regular.otf`, `HYPWonSerif-Bold.otf` | 제목, 짧은 본문 |
| 화양 원명조 잔 (HYPWonSerif Zan) | `HYPWonSerif-ZanRegular.otf`, `HYPWonSerif-ZanBold.otf` | 제목, 연출 전용 |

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

### 공통 사양

- 한글 11,172자(현대 한글 완성형 전체)와 한글 자모
- 영문, 숫자, Noto Serif KR이 지원하는 한자·기호 (글꼴당 24,809 글리프)
- Regular(400), Bold(700) 두 굵기
- CFF 기반 OpenType(`.otf`)
- 커닝, 세로쓰기 대체 글리프 같은 OpenType 기능은 없습니다.

## 설치

1. [Releases](https://github.com/HY-Project/HYPFonts/releases/latest)에서 `.otf` 파일을 받습니다.
2. Windows: 파일을 오른쪽 클릭 → **설치** (모든 사용자용은 **모든 사용자용으로 설치**)
   macOS: 파일을 더블 클릭 → **서체 설치**
3. 프로그램의 글꼴 목록에서 `화양 원명조` / `화양 원명조 잔`을 고릅니다. 영어 환경에서는 `HYPWonSerif` / `HYPWonSerif Zan`으로 보입니다.

> **이전 버전(HWYWonSerif)을 설치했다면** 먼저 지우고 새 버전을 설치하세요. v1.001부터 이름이 `HWYWonSerif`에서 `HYPWonSerif`로 바뀌었기 때문에, 둘 다 설치하면 목록에 같은 글꼴이 두 번 나옵니다.

## 라이선스

[SIL Open Font License 1.1](OFL.txt). 개인·상업 용도 모두 자유롭게 쓰고, 문서·게임·앱에 넣어 배포할 수 있습니다. 글꼴 파일 자체를 판매할 수는 없고, 고쳐서 배포하려면 같은 OFL로 배포해야 합니다.

- Copyright © 2026 HY Project
- 원본 글꼴: Noto Serif KR, © 2017-2024 Adobe (http://www.adobe.com/)

## 변경 내역

### v1.001 (2026-11-30)

- 브랜드를 HWY Fonts에서 **HYP Fonts**로 바꿨습니다. 글꼴 이름은 `HWYWonSerif` → `HYPWonSerif`, 파일 이름도 같이 바뀌었습니다.
- 저작권자를 **HY Project**로 명시했습니다. (제작사 정보도 HY Project로 변경)
- Regular의 스타일 정보(OS/2 fsSelection)에 빠져 있던 Regular 표시를 고쳤습니다.
- 글자 모양은 v1.000과 같습니다.

### v1.000

- 화양 원명조 / 화양 원명조 잔 최초 제작 (HWYWonSerif)

---

## English

**HYP Fonts** is the font repository of **HY Project**. These typefaces were made for the horror game *Memories of the Past* (「과거의 추억」).

**Download the fonts from [Releases](https://github.com/HY-Project/HYPFonts/releases/latest).**

### Why "Hwayang"?

The name comes from Hwayang High School (花様高等学校), where *Memories of the Past* takes place. The game uses **HYPWonSerif Zan** for its Korean title and effect text.

### The fonts

- **HYPWonSerif (화양 원명조)**: Regular and Bold. Built from Google and Adobe's open-source [Noto Serif KR](https://fonts.google.com/noto/specimen/Noto+Serif+KR): a script cuts, scratches and splinters every outline into a horror display style. Letter structure and spacing stay the same as the original, so it is still readable at body-text sizes (about 30 px).
- **HYPWonSerif Zan (화양 원명조 잔)**: ZanRegular and ZanBold. Much deeper cuts, made only for display. *Zan* (殘) means "remnant" or "ruin". **Zan gives up legibility on purpose. Use it for titles and effects, not body text.**

Both families cover all 11,172 modern Hangul syllables, Hangul Jamo, Latin, digits, and the Hanja and symbols of Noto Serif KR (24,809 glyphs per font). The files are CFF-based OpenType (`.otf`), and they have no OpenType features such as kerning.

### Installing

Download the `.otf` files from Releases and install them (Windows: right-click → *Install*; macOS: double-click → *Install Font*). They show up as `HYPWonSerif` / `HYPWonSerif Zan`, or as `화양 원명조` / `화양 원명조 잔` on Korean systems. If you installed the old `HWYWonSerif` fonts, remove them first, because the family name changed in v1.001.

### License

[SIL Open Font License 1.1](OFL.txt). You can use the fonts freely, including commercially, and embed them in documents, games and apps. You cannot sell the font files on their own, and any modified version must also be released under the OFL.

Copyright © 2026 HY Project. Based on Noto Serif KR, © 2017-2024 Adobe (http://www.adobe.com/).
