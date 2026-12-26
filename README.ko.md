# Motion Prompt 한국어 안내

[简体中文](README.md) | **한국어** | [English](README.en.md) | [日本語](README.ja.md)

AI와 협업할 때 원하는 시각 효과를 이름으로 정확히 전달할 수 있도록 정리한 시각 프롬프트·라이브 샘플 라이브러리입니다. 총 11개 팩, 264개 번호 항목으로 모션 그래픽, 카메라 워크·전환, UI 컴포넌트, 웹·랜딩페이지 효과, 사진·조명, AI 일러스트 스타일, 프레젠테이션 도해·차트를 다룹니다. 모든 항목은 라이브 애니메이션, 한국어 한 줄 설명, AI 요청 예시, 3단계 구현 요약(원본 영문 기술 파라미터 펼치기 지원), 바로 복사 가능한 한국어 프롬프트, 외부 의존성 없는 Canvas 2D 참고 코드를 제공합니다.

| 모션 그래픽 (중국어 샘플) | 카메라 워크·전환 (중국어 샘플) |
|---|---|
| ![모션 그래픽 중국어 샘플 01–08](assets/preview-motion-zh.gif) | ![카메라 워크 중국어 샘플 01–08](assets/preview-camera-zh.gif) |

| 모션 그래픽 (원본 일본어) | 카메라 워크·전환 (원본 영어) |
|---|---|
| ![모션 그래픽 원본 일본어 샘플 01–08](assets/preview-motion.gif) | ![카메라 워크 원본 영어 샘플 01–08](assets/preview-camera.gif) |

- **라이브 갤러리 (한국어 바로 열기)**: https://paipiange2.github.io/motion-prompt-zh/?lang=ko
- **크리에이터 사례 (한국어)**: https://paipiange2.github.io/motion-prompt-zh/found.html?lang=ko
- **다국어 용어집 색인**: [`packs/README.md`](packs/README.md)

## 프로젝트 출처

이 저장소는 일본 크리에이터 **오타키 쇼헤이(Shohei Ohtaki / 大滝昇平)**가 MIT 라이선스로 공개한 [showheyohtaki/motion-prompt](https://github.com/showheyohtaki/motion-prompt)를 바탕으로 중국어·한국어 UI, 264개 전 항목 설명·프롬프트, 다국어 API 및 에이전트 스킬을 확장한 버전입니다. 원작자 X 계정: [@showheyohtaki](https://x.com/showheyohtaki).

원작자의 X 게시물(일본어):

- [웹 애니메이션 영감 원문](https://x.com/showheyohtaki/status/2108065874511077598) (영감 출처이며 저장소의 `lp` / `lp2` / `lp3` 팩은 새로 제작됨)
- [카메라 워크](https://x.com/showheyohtaki/status/2109112248832503895)
- [모션 그래픽](https://x.com/showheyohtaki/status/2109840044554891464)

## 한국어 목록

| 번호 | 팩 | 수량 | 한국어 용어집 | 다른 언어 |
|---|---|---|---|---|
| 001–024 | `motion` — 모션 그래픽 | 24 | [한국어](packs/motion/README.ko.md) | [简体中文](packs/motion/README.zh-Hans.md) · [繁體中文](packs/motion/README.zh-Hant.md) · [English](packs/motion/README.md) · [日本語](packs/motion/README.ja.md) · [Español](packs/motion/README.es.md) |
| 025–048 | `camera` — 카메라 워크와 전환 | 24 | [한국어](packs/camera/README.ko.md) | [简体中文](packs/camera/README.zh-Hans.md) · [繁體中文](packs/camera/README.zh-Hant.md) · [English](packs/camera/README.md) · [日本語](packs/camera/README.ja.md) · [Español](packs/camera/README.es.md) |
| 049–072 | `ui` — UI 컴포넌트 | 24 | [한국어](packs/ui/README.ko.md) | [简体中文](packs/ui/README.zh-Hans.md) · [繁體中文](packs/ui/README.zh-Hant.md) · [English](packs/ui/README.md) · [日本語](packs/ui/README.ja.md) · [Español](packs/ui/README.es.md) |
| 073–096 | `lp` — 랜딩페이지·웹 효과 | 24 | [한국어](packs/lp/README.ko.md) | [简体中文](packs/lp/README.zh-Hans.md) · [繁體中文](packs/lp/README.zh-Hant.md) · [English](packs/lp/README.md) · [日本語](packs/lp/README.ja.md) · [Español](packs/lp/README.es.md) |
| 097–120 | `photo` — 사진 룩·조명 | 24 | [한국어](packs/photo/README.ko.md) | [简体中文](packs/photo/README.zh-Hans.md) · [繁體中文](packs/photo/README.zh-Hant.md) · [English](packs/photo/README.md) · [日本語](packs/photo/README.ja.md) · [Español](packs/photo/README.es.md) |
| 121–144 | `motion2` — 모션 그래픽 2 | 24 | [한국어](packs/motion2/README.ko.md) | [简体中文](packs/motion2/README.zh-Hans.md) · [繁體中文](packs/motion2/README.zh-Hant.md) · [English](packs/motion2/README.md) · [日本語](packs/motion2/README.ja.md) · [Español](packs/motion2/README.es.md) |
| 145–168 | `lp2` — 랜딩페이지·웹 효과 2 | 24 | [한국어](packs/lp2/README.ko.md) | [简体中文](packs/lp2/README.zh-Hans.md) · [繁體中文](packs/lp2/README.zh-Hant.md) · [English](packs/lp2/README.md) · [日本語](packs/lp2/README.ja.md) · [Español](packs/lp2/README.es.md) |
| 169–192 | `camera2` — 카메라 워크와 전환 2 | 24 | [한국어](packs/camera2/README.ko.md) | [简体中文](packs/camera2/README.zh-Hans.md) · [繁體中文](packs/camera2/README.zh-Hant.md) · [English](packs/camera2/README.md) · [日本語](packs/camera2/README.ja.md) · [Español](packs/camera2/README.es.md) |
| 193–216 | `artstyle` — 일러스트·화풍 스타일 | 24 | [한국어](packs/artstyle/README.ko.md) | [简体中文](packs/artstyle/README.zh-Hans.md) · [繁體中文](packs/artstyle/README.zh-Hant.md) · [English](packs/artstyle/README.md) · [日本語](packs/artstyle/README.ja.md) · [Español](packs/artstyle/README.es.md) |
| 217–240 | `diagram` — 슬라이드 도해·차트 | 24 | [한국어](packs/diagram/README.ko.md) | [简体中文](packs/diagram/README.zh-Hans.md) · [繁體中文](packs/diagram/README.zh-Hant.md) · [English](packs/diagram/README.md) · [日本語](packs/diagram/README.ja.md) · [Español](packs/diagram/README.es.md) |
| 241–264 | `lp3` — 랜딩페이지·웹 효과 3 | 24 | [한국어](packs/lp3/README.ko.md) | [简体中文](packs/lp3/README.zh-Hans.md) · [繁體中文](packs/lp3/README.zh-Hant.md) · [English](packs/lp3/README.md) · [日本語](packs/lp3/README.ja.md) · [Español](packs/lp3/README.es.md) |

## 사용 방법

1. **웹에서 바로 검색·복사 (설치 불필요)**: [한국어 갤러리](https://paipiange2.github.io/motion-prompt-zh/?lang=ko)에서 팩을 고르거나 한국어·영어·중국어·번호(예: `돌리 줌`, `수채화`, `032`)로 검색한 뒤 카드를 열어 「프롬프트 복사」를 누르세요. 여러 카드를 「선택」해 하단에서 한 번에 복사하거나 공유 링크(`?lang=ko&pick=032`)를 만들 수도 있습니다.
2. **AI 코딩 도구 스킬 설치 (Claude Code / Codex)**:
   ```sh
   npx skills add paipiange2/motion-prompt-zh
   ```
   설치 후 AI에게 「motion-prompt 한국어 라이브러리 열어줘」라고 말하면 브라우저가 열리고, 고른 뒤 「AI에게 보내기」를 눌러 프로젝트에 바로 적용할 수 있습니다.
3. **CLI 직접 실행** (Node.js 18+):
   ```sh
   node skills/motion-prompt/scripts/motion-prompt.mjs search 돌리 줌
   node skills/motion-prompt/scripts/motion-prompt.mjs prompt --lang ko 032
   node skills/motion-prompt/scripts/motion-prompt.mjs get --lang ko 032
   node skills/motion-prompt/scripts/motion-prompt.mjs pick --lang ko --local
   ```
   한글 키워드로 `search`하면 자동으로 `--lang ko`로 전환되며, 정적 API는 `https://paipiange2.github.io/motion-prompt-zh/api/v1/ko/`에서 제공됩니다.

## 로컬 미리보기

```sh
git clone https://github.com/paipiange2/motion-prompt-zh.git
cd motion-prompt-zh
python -m http.server 8766 --bind 127.0.0.1
```

브라우저에서 `http://127.0.0.1:8766/?lang=ko`를 열면 264개 라이브 샘플을 한국어로 확인할 수 있습니다.

## 나만의 라이브러리 만들기

[`make-your-own/`](make-your-own/README.md)에는 다른 언어 번역, 나만의 전문 분야 라이브러리 제작, 한 장짜리 요약 이미지 생성을 위한 프롬프트와 영상 렌더링 스크립트가 들어 있습니다. 새 용어나 팩을 추가하려면 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고해 주세요.

## 라이선스 및 크레딧

- [MIT License](LICENSE) © 2026 Shohei Ohtaki (코드 복제 시 파일 첫 줄의 라이선스 주석을 유지해 주세요).
- 에이전트 스킬과 정적 API 구조는 [Lucian UX/UI Prompt](https://lucianlabs.dev/uxui-prompt/)에서 영감을 받았습니다([THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)).
- 수정·삭제 요청은 [GitHub 이슈 폼](https://github.com/paipiange2/motion-prompt-zh/issues/new?template=3-removal.yml)을 이용해 주세요.
