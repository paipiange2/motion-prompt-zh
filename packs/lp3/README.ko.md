<!-- tools/build.mjs가 meta.json에서 생성한 파일입니다. 수정하려면 이 파일이 아니라 meta.json을 편집하세요. -->

# 랜딩 페이지 & 웹 효과 3탄

24 개 용어 · #241–264 · 팩 `lp3` · 언어: [English](README.md) / [Español](README.es.md) / [日本語](README.ja.md) / [简体中文](README.zh-Hans.md) / [繁體中文](README.zh-Hant.md)

원하는 이름을 찾았다면 그대로 AI에게 말해 보세요. 길이, 강도, 움직일 대상을 덧붙이면 의도에 더 가까워집니다.

![랜딩 페이지 & 웹 효과 3탄 — 샘플](../../assets/preview-lp3.gif)

## 스크롤·드래그 효과

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#241](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#241) | **스크롤리텔링** | Scrollytelling | 글을 내려 읽으면 옆에 고정된 그림이 함께 바뀌는 연출 | 서비스의 하루를 스크롤리텔링으로 만들어 줘. 왼쪽 글이 3단계를 지나가는 동안 오른쪽에 고정된 일러스트가 아침, 낮, 밤으로 바뀌게 해 줘. |
| [#242](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#242) | **스크롤 이미지 시퀀스** | Image sequence on scroll | 스크롤할 때마다 연속 프레임을 바꿔 제품을 회전시키는 연출 | 신제품 캔을 스크롤 이미지 시퀀스로 돌려 줘. 스크롤 위치에 따라 36장을 전환해 섹션 끝까지 내리면 정확히 한 바퀴 돌게 해 줘. |
| [#243](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#243) | **벨로시티 스큐** | Velocity skew | 빠르게 스크롤하는 동안 이미지가 속도에 맞춰 기울어지는 효과 | 포트폴리오 그리드에 벨로시티 스큐를 넣어 줘. 스크롤 속도에 따라 이미지가 최대 9°까지 기울었다가 스크롤이 멈추면 똑바로 돌아오게 해 줘. |
| [#244](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#244) | **멀티 스크롤 (분할 역방향 스크롤)** | Multi-scroll (split scrolling) | 좌우 두 열이 서로 반대 방향으로 스크롤되는 연출 | 서비스 소개를 멀티 스크롤로 만들어 줘. 왼쪽은 제목, 오른쪽은 사진으로 두고 스크롤할 때마다 왼쪽은 위로, 오른쪽은 아래로 움직여 다음 쌍이 맞물리게 해 줘. |
| [#245](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#245) | **축소형 헤더** | Shrinking header | 스크롤하면 상단 바가 슬림한 플로팅 알약 모양으로 줄어드는 효과 | 축소형 헤더로 만들어 줘. 처음 70px 스크롤하는 동안 전체 너비 흰색 바가 상단에 떠 있는 슬림한 검은 알약 모양으로 바뀌게 해 줘. |
| [#246](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#246) | **리빌 푸터** | Reveal footer | 본문이 위로 올라가면서 아래 고정된 푸터가 드러나는 효과 | 푸터를 리빌 푸터로 만들어 줘. 본문 뒤쪽 뷰포트 하단에 고정해 두고 끝까지 스크롤하면 본문이 위로 들려 올라가며 푸터가 나타나게 해 줘. |
| [#247](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#247) | **커버 플로우** | Cover Flow | 기울어진 커버들이 중앙으로 회전해 정면을 향하는 3D 브라우징 | 신규 앨범을 커버 플로우로 보여 줘. 가운데 한 장은 정면을 향하고 양옆 커버는 62° 기울어져 겹치게 하고, 넘길 때마다 다음 커버가 정면으로 돌아오게 해 줘. 바닥 반사도 넣어 줘. |
| [#248](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#248) | **무한 캔버스** | Infinite canvas | 어느 방향으로 드래그해도 끝없이 펼쳐지는 2D 탐색 공간 | 포트폴리오를 무한 캔버스로 만들어 줘. 상하좌우 어느 방향으로든 드래그할 수 있고 프로젝트 타일이 반복되어 끝이 없게 해 줘. |

## 포인터 인터랙션

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#249](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#249) | **독 확대 효과** | Dock magnification | 커서가 가까워질수록 아이콘이 커지며 주변을 밀어내는 효과 | 하단 메뉴에 독 확대 효과를 넣어 줘. 커서에 가까운 아이콘은 최대 1.85배까지 커지면서 옆 아이콘들을 자연스럽게 밀어내게 해 줘. |
| [#250](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#250) | **홀로그램 카드** | Holographic card | 기울일 때마다 표면 위로 무지갯빛 광택이 흐르는 카드 효과 | 멤버십 카드를 홀로그램 카드로 만들어 줘. 커서 방향으로 최대 24°까지 기울고 무지개 호일과 흰색 반사광이 커서를 따라 흐르게 해 줘. |
| [#251](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#251) | **이미지 트레일** | Image trail | 커서가 지나간 궤적을 따라 사진들이 줄지어 남는 효과 | 히어로 제목 위에 이미지 트레일을 넣어 줘. 커서를 움직이면 0.12초마다 작업 사진이 한 장씩 놓이고 0.85초에 걸쳐 작아지며 사라지게 해 줘. |
| [#252](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#252) | **유체 시뮬레이션** | Fluid simulation | 커서가 지나가면 소용돌이치는 컬러 연기가 피어오르는 효과 | 히어로 배경에 유체 시뮬레이션을 넣어 줘. 커서가 지나간 자리에서 5가지 색 연기가 피어올라 소용돌이치며 1.4초에 걸쳐 흩어지게 해 줘. |
| [#253](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#253) | **스크래치 카드** | Scratch to reveal | 문질러 코팅을 벗기면 아래 숨겨진 내용이 드러나는 효과 | 쿠폰을 스크래치 카드로 만들어 줘. 드래그해 문지른 부분만 코팅이 지워지고 일정 이상 긁으면 전체가 사라지며 "30% OFF"가 크게 나타나게 해 줘. |
| [#254](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#254) | **스와이프 카드** | Swipe cards | 카드를 좌우로 밀어 넘겨 선택하거나 건너뛰는 인터랙션 | 추천 레시피를 스와이프 카드로 만들어 줘. 오른쪽으로 밀면 "LIKE", 왼쪽으로 밀면 "NOPE" 도장이 뜨고 카드가 기울며 날아간 뒤 다음 카드가 올라오게 해 줘. |
| [#255](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#255) | **스플릿 플랩 디스플레이** | Split-flap display | 공항 출발 안내판처럼 글자 판이 위아래로 팔락이며 바뀌는 연출 | 히어로의 목적지와 시간을 스플릿 플랩 디스플레이로 보여 줘. 각 글자 타일이 3~5번씩 넘어가며 다음 글자에 멈추고 왼쪽부터 0.045초씩 시차를 둬 줘. |
| [#256](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#256) | **FLIP 애니메이션** | FLIP animation | 필터링 후 남은 카드가 기존 위치에서 새 자리로 부드럽게 이동하는 기법 | 포트폴리오 필터에 FLIP 애니메이션을 적용해 줘. 제외된 카드는 작아지며 사라지고 남은 카드는 0.65초 동안 원래 자리에서 새 자리로 미끄러져 정렬되게 해 줘. |

## 배경·질감

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#257](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#257) | **리퀴드 글래스** | Liquid glass | 물방울 렌즈처럼 뒤쪽 화면을 가장자리에서 굴절·확대하는 유리 효과 | 하단 메뉴를 리퀴드 글래스로 만들어 줘. 둥근 바 안쪽 배경을 1.2배 확대하고 가장자리로 갈수록 최대 1.7배까지 더 강하게 굴절시키며 위쪽 테두리에 흰 하이라이트를 넣어 줘. |
| [#258](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#258) | **플루티드 글래스** | Fluted glass | 세로 홈이 파인 모루 유리 너머로 색채가 일렁이며 비치는 효과 | 히어로 오른쪽 절반에 플루티드 글래스를 씌워 줘. 16px 간격의 세로 홈마다 뒤쪽 색과 글자가 좁게 압축돼 비치고 왼쪽은 하이라이트, 오른쪽은 그림자가 지게 해 줘. |
| [#259](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#259) | **리퀴드 메탈** | Liquid metal | 녹아내린 금속 표면처럼 반사광이 출렁이며 흐르는 질감 효과 | 제목 텍스트를 리퀴드 메탈 질감으로 만들어 줘. 은색, 흰색, 파란색 반사가 녹은 금속처럼 끊임없이 일렁이며 흐르게 해 줘. |
| [#260](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#260) | **커스틱스 (물결 빛무늬)** | Caustics | 물결에 모인 빛이 수면 아래 바닥에서 그물처럼 일렁이는 효과 | 수영장 페이지 배경을 커스틱스로 만들어 줘. 파란색에서 하늘색으로 이어지는 물 바닥 위에 흰 빛 그물이 끊임없이 일렁이게 해 줘. |
| [#261](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#261) | **나뭇잎 그림자 빛** | Dappled light | 벽면 위로 비스듬한 햇살과 나뭇잎 그림자가 살랑이는 효과 | 제품 페이지 배경에 나뭇잎 그림자 빛을 넣어 줘. 벽에 비스듬히 비치는 햇살 위로 흐릿한 나뭇잎 그림자가 4.7초 주기로 천천히 흔들리게 해 줘. |
| [#262](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#262) | **등고선 패턴** | Topographic contour lines | 지형 등고선 곡선이 천천히 형태를 바꾸며 흐르는 배경 효과 | 연구소 행사 페이지 배경을 등고선 패턴으로 만들어 줘. 밝은 바탕 위에 농도가 다른 파란 등고선 11개를 그리고 지형이 천천히 변하게 해 줘. |
| [#263](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#263) | **하프톤** | Halftone | 일정한 격자 위 점의 크기로 명암과 그림을 표현하는 인쇄 효과 | 키 비주얼을 하프톤으로 렌더링해 줘. 8px 격자 위 점 크기를 밝기에 맞추고 진파랑과 중간 파랑 망점을 서로 다른 각도로 겹쳐 줘. |
| [#264](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#264) | **CRT 효과** | CRT effect | 주사선과 색수차, 빛 번짐으로 옛 브라운관 화면을 재현하는 효과 | 게임 공개 페이지에 CRT 효과를 입혀 줘. 3px 간격 주사선, 색수차, 아래로 흐르는 밝은 띠, 어두운 모서리를 넣어 줘. |

번호를 클릭하면 갤러리의 라이브 샘플이 열립니다. 개별 용어의 타이밍·이징 수치와 참고 코드: `api/v1/ko/e/<id>.txt` ([#241](../../api/v1/ko/e/241.txt)).

[전체 팩 목록](../README.md)
