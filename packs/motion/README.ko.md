<!-- tools/build.mjs가 meta.json에서 생성한 파일입니다. 수정하려면 이 파일이 아니라 meta.json을 편집하세요. -->

# 모션 그래픽 동작

24 개 용어 · #001–024 · 팩 `motion` · 언어: [English](README.md) / [Español](README.es.md) / [日本語](README.ja.md) / [简体中文](README.zh-Hans.md) / [繁體中文](README.zh-Hant.md)

원하는 이름을 찾았다면 그대로 AI에게 말해 보세요. 길이, 강도, 움직일 대상을 덧붙이면 의도에 더 가까워집니다.

![모션 그래픽 동작 — 샘플](../../assets/preview-motion.gif)

## 등장 및 텍스트 연출

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#001](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#001) | **팝인** | Pop-in | 통통 튀어 오르듯 탄성 있게 나타나는 효과 | 로고를 팝인으로 등장시켜 줘. 길이는 약 0.4초로 하고 오버슈트는 살짝만 넣어 줘. |
| [#002](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#002) | **스태거** | Stagger | 여러 요소가 미세한 시차를 두고 차례대로 나타나는 효과 | 카드 5장을 스태거로 왼쪽에서 오른쪽으로 0.08초 간격으로 등장시켜 줘. |
| [#003](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#003) | **버스트** | Burst | 요소가 나타나는 순간 선과 점이 사방으로 팡 터져 나가는 효과 | 하트가 나타나는 순간 주변에 버스트를 넣어 줘. 짧은 선 8개가 0.3초 만에 퍼지며 사라지게 해 줘. |
| [#004](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#004) | **라인 드로우** | Line draw | 선을 직접 그려 나가듯 경로를 따라 점차 길어지는 효과 | 차트 선을 왼쪽에서부터 1.2초 동안 라인 드로우로 그려지게 해 줘. |
| [#005](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#005) | **마스크 리빌** | Mask reveal | 보이지 않는 경계선 뒤에서 텍스트가 스르륵 밀려 나오는 효과 | 타이틀을 아래에서 위로 마스크 리빌로 0.6초 동안 띄워 줘. 각 줄은 살짝 시차를 둬. |
| [#006](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#006) | **타이프라이터** | Typewriter | 타자기로 치듯 글자가 한 글자씩 차례로 나타나는 효과 | 이 문장에 타이프라이터 효과를 넣어 줘. 글자당 0.05초 속도로 하고 끝에 커서를 남겨 줘. |
| [#007](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#007) | **카운트업** | Count-up | 숫자가 목표값까지 빠르게 올라가며 멈추는 효과 | 숫자를 1.5초 동안 0에서 1,280까지 카운트업해 줘. 끝부분에서는 속도가 느려지게 해 줘. |
| [#008](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#008) | **키네틱 타이포그래피** | Kinetic typography | 말의 의미와 리듬에 맞춰 글자가 움직이고 커지며 회전하는 연출 | 이 내레이션을 키네틱 타이포그래피로 만들어 줘. 강조할 단어는 크게 키우고 비트에 맞춰 띄워 줘. |

## 모션 디테일

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#009](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#009) | **이징** | Easing | 등속 대신 가속과 감속을 주어 움직임을 자연스럽게 만드는 기법 | 이 이동에 이즈아웃(ease-out) 이징을 적용해서 멈출 때 부드럽게 감속되게 해 줘. |
| [#010](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#010) | **오버슈트** | Overshoot | 목표 지점을 살짝 지나쳤다가 되돌아오며 안착하는 움직임 | 게이지 바늘에 오버슈트를 넣어 줘. 목표치를 약 10% 넘겼다가 돌아오게 해 줘. |
| [#011](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#011) | **스쿼시 앤 스트레치** | Squash & stretch | 찌그러뜨리고 늘려서 물체의 탄성과 무게감을 표현하는 기법 | 공이 착지할 때 스쿼시 앤 스트레치를 넣어 줘. 눌리는 정도는 과하지 않게 살짝만 해 줘. |
| [#012](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#012) | **셰이프 모프** | Shape morph | 한 도형이 다른 도형으로 매끄럽게 변형되는 효과 | 원을 0.8초 동안 셰이프 모프로 별 모양으로 바꿔 줘. 색도 파란색에서 노란색으로 변하게 해 줘. |
| [#013](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#013) | **리퀴드 모션** | Liquid motion | 도형이 액체처럼 흐르고 갈라지며 하나로 합쳐지는 움직임 | 로고 등장을 리퀴드 모션으로 만들어 줘. 물방울들이 모여서 로고 형태를 이루게 해 줘. |
| [#014](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#014) | **모션 트레일** | Motion trail | 움직이는 물체 뒤로 점점 흐려지는 잔상이 따라오는 효과 | 날아가는 원에 모션 트레일을 추가해 줘. 뒤로 5개의 잔상이 서서히 사라지게 해 줘. |
| [#015](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#015) | **파티클** | Particles | 수많은 작은 조각이 뿜어져 나와 사방으로 흩어지는 효과 | 성공하는 순간 화면 아래에서 4가지 색의 파티클이 솟아올라 1.5초 안에 모두 떨어지게 해 줘. |
| [#016](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#016) | **패럴랙스** | Parallax | 가까운 레이어와 먼 레이어의 이동 속도를 달리해 입체감을 주는 효과 | 이 풍경을 3개 레이어로 나누고 가까운 레이어일수록 빠르게 움직이게 패럴랙스를 넣어 줘. |

## 전환 및 강조

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#017](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#017) | **마스크 트랜지션** | Mask transition | 커지는 도형 안쪽에서 다음 장면이 드러나는 화면 전환 | 마스크 트랜지션으로 다음 장면으로 넘어가 줘. 가운데에서 원이 0.7초 동안 커지게 해 줘. |
| [#018](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#018) | **셰이프 트랜지션** | Shape transition | 도형이 화면을 덮었다가 지나가며 다음 장면을 드러내는 전환 | 셰이프 트랜지션으로 장면을 전환해 줘. 사선 컬러 띠 4개가 왼쪽에서 훑고 지나가게 해 줘. |
| [#019](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#019) | **리퀴드 트랜지션** | Liquid transition | 액체가 화면을 흘러 덮으며 다음 장면으로 바뀌는 전환 | 여기엔 리퀴드 트랜지션을 써 줘. 파란 잉크가 위에서 흘러내려 화면을 채우게 해 줘. |
| [#020](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#020) | **줌 스루** | Zoom through | 물체 안쪽으로 확대해 통과하며 다음 장면으로 넘어가는 전환 | 로고의 'O' 글자 구멍 안으로 0.6초 동안 가속 줌 스루해서 다음 장면으로 넘어가 줘. |
| [#021](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#021) | **플립** | Flip | 카드를 뒤집듯 축을 중심으로 회전해 뒷면을 보여 주는 효과 | 요금제 카드를 0.5초 동안 플립해서 뒷면 상세 내용을 보여 줘. |
| [#022](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#022) | **라이트 스윕** | Light sweep | 빛의 띠가 물체 표면을 비스듬히 스쳐 지나가는 효과 | 로고가 자리를 잡은 뒤에 왼쪽 위에서 오른쪽 아래로 은은한 라이트 스윕을 한 번 넣어 줘. |
| [#023](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#023) | **글리치** | Glitch | 신호 오류처럼 화면이 어긋나고 색이 분리되는 효과 | 타이틀에 짧은 글리치를 넣어 줘. 0.3초 동안 약간의 색수차만 주고 화면 깜빡임은 빼 줘. |
| [#024](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#024) | **임팩트 셰이크** | Impact shake | 무거운 요소가 떨어지는 충격으로 화면 전체가 흔들리는 효과 | 헤드라인이 착지할 때 임팩트 셰이크를 넣어 줘. 0.4초 안에 흔들림이 잦아들게 해 줘. |

번호를 클릭하면 갤러리의 라이브 샘플이 열립니다. 개별 용어의 타이밍·이징 수치와 참고 코드: `api/v1/ko/e/<id>.txt` ([#001](../../api/v1/ko/e/001.txt)).

[전체 팩 목록](../README.md)
