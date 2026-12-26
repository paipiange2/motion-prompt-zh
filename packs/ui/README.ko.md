<!-- tools/build.mjs가 meta.json에서 생성한 파일입니다. 수정하려면 이 파일이 아니라 meta.json을 편집하세요. -->

# UI 컴포넌트 이름

24 개 용어 · #049–072 · 팩 `ui` · 언어: [English](README.md) / [Español](README.es.md) / [日本語](README.ja.md) / [简体中文](README.zh-Hans.md) / [繁體中文](README.zh-Hant.md)

원하는 이름을 찾았다면 그대로 AI에게 말해 보세요. 길이, 강도, 움직일 대상을 덧붙이면 의도에 더 가까워집니다.

## 열기 및 오버레이

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#049](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#049) | **모달 대화상자** | Modal dialog | 배경을 어둡게 가리고 화면 중앙에 열리는 팝업 창 | 삭제 버튼을 누르면 모달 대화상자로 확인 창을 띄워 줘. 배경은 약 40% 어둡게 하고 0.3초 동안 살짝 커지며 페이드인 해 줘. |
| [#050](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#050) | **드로어 (오프캔버스)** | Drawer (Off-canvas) | 화면 옆에서 미끄러지듯 열려 나오는 메뉴 패널 | 메뉴 버튼을 누르면 왼쪽에서 드로어가 열리게 해 줘. 너비는 화면의 40%, 0.4초 동안 슬라이드인 되고 배경은 살짝 어두워지게 해 줘. |
| [#051](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#051) | **바텀 시트** | Bottom sheet | 화면 아래쪽에서 위로 미끄러져 올라오는 패널 | '자세히 보기'를 탭하면 바텀 시트로 상세 정보를 띄워 줘. 화면 높이의 40%로 0.4초 동안 올라오고 아래로 드래그하면 닫히게 해 줘. |
| [#052](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#052) | **아코디언** | Accordion | 제목을 클릭해 숨겨진 내용을 펼치거나 접는 컴포넌트 | FAQ를 아코디언으로 만들어 줘. 클릭한 항목은 0.35초 동안 펼쳐지고 화살표는 180° 회전하게 해 줘. |
| [#053](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#053) | **드롭다운 (셀렉트)** | Dropdown (select) | 입력 필드를 클릭하면 아래로 선택 목록이 펼쳐지는 컴포넌트 | 지역 필드를 드롭다운으로 만들어 줘. 0.25초 만에 아래로 옵션이 펼쳐지고 하나를 선택하면 값이 채워지며 닫히게 해 줘. |
| [#054](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#054) | **툴팁** | Tooltip | 요소에 마우스를 올리면 짧은 설명이 말풍선으로 뜨는 컴포넌트 | 물음표 아이콘에 툴팁을 붙여 줘. 호버 후 0.2초 뒤에 위쪽에 설명이 나타나고 마우스를 떼면 사라지게 해 줘. |
| [#055](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#055) | **팝오버** | Popover | 버튼을 클릭하면 그 버튼을 가리키는 작은 패널이 열리는 컴포넌트 | '상세' 버튼에 팝오버를 붙여 줘. 클릭하면 오른쪽에 작은 패널이 0.3초 동안 열리고 확인을 누르면 닫히게 해 줘. |
| [#056](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#056) | **토스트 알림** | Toast notification | 화면 구석에 짧은 알림이 떴다가 자동으로 사라지는 컴포넌트 | 저장 후 오른쪽 아래에 '저장됨' 토스트 알림을 띄워 줘. 오른쪽에서 0.35초 동안 슬라이드인 되고 2초 뒤 자동으로 사라지게 해 줘. |

## 선택 및 전환

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#057](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#057) | **탭** | Tabs | 상단 라벨을 클릭해 같은 공간의 콘텐츠 패널을 전환하는 컴포넌트 | 요금 페이지 상단에 탭 3개를 넣어 줘. 클릭하면 밑줄이 0.25초 동안 이동하고 콘텐츠는 0.2초 동안 크로스페이드 되게 해 줘. |
| [#058](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#058) | **캐러셀** | Carousel | 여러 항목을 가로로 넘겨 한 번에 하나씩 보여 주는 슬라이드 컴포넌트 | 상단 이미지를 캐러셀로 만들어 줘. 오른쪽 화살표를 누르면 0.4초 동안 한 장씩 넘어가고 아래에 위치 점을 표시해 줘. |
| [#059](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#059) | **토글 스위치** | Toggle switch | 설정을 즉시 켜거나 끄는 스위치 컴포넌트 | 알림 설정마다 토글 스위치를 넣어 줘. 손잡이가 0.2초 동안 이동하고 켜지면 트랙이 파란색으로 바뀌게 해 줘. |
| [#060](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#060) | **세그먼트 컨트롤** | Segmented control | 붙어 있는 버튼 모음 중 하나를 골라 뷰를 전환하는 컴포넌트 | 차트 위에 일 / 주 / 월 세그먼트 컨트롤을 넣어 줘. 선택 배경이 0.25초 동안 미끄러지고 차트도 함께 바뀌게 해 줘. |
| [#061](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#061) | **필터 칩** | Filter chips | 클릭해 필터 조건을 켜고 끄며 조합하는 알약 모양 버튼 | 목록 위에 필터 칩을 넣어 줘. 클릭한 칩은 체크 표시와 함께 파랗게 바뀌고 0.15초 안에 목록이 필터링되게 해 줘. |
| [#062](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#062) | **레인지 슬라이더** | Range slider | 트랙 위의 양쪽 손잡이로 최솟값과 최댓값 범위를 고르는 컴포넌트 | 가격 필터를 양쪽 손잡이가 있는 레인지 슬라이더로 만들어 줘. 드래그하는 동안 각 값을 말풍선으로 띄워 줘. |
| [#063](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#063) | **스테퍼 (+/−)** | Stepper (+/−) | 플러스와 마이너스 버튼으로 숫자를 1씩 조절하는 컴포넌트 | 수량 입력칸을 스테퍼로 만들어 줘. +와 −로 1씩 증감하고 누를 때마다 숫자가 0.25초 동안 살짝 튀게 해 줘. |
| [#064](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#064) | **페이지네이션** | Pagination | 번호 버튼을 눌러 여러 페이지로 나뉜 목록을 이동하는 컴포넌트 | 검색 결과 아래에 페이지네이션을 넣어 줘. 현재 페이지는 파란 원으로 0.2초 만에 옮겨 가고 목록도 바뀌게 해 줘. |

## 탐색 및 상태 피드백

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#065](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#065) | **햄버거 메뉴** | Hamburger menu | 메뉴를 여닫는 가로 세 줄 모양 아이콘 버튼 | 모바일 헤더 오른쪽에 햄버거 메뉴를 넣어 줘. 탭하면 세 줄이 0.3초 만에 ×로 바뀌며 위에서 메뉴가 내려오게 해 줘. |
| [#066](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#066) | **브레드크럼** | Breadcrumbs | 사이트 계층 구조에서 현재 페이지 위치를 보여 주는 경로 링크 | 글 상단에 '홈 › 강좌 › 웹 디자인' 브레드크럼을 넣어 줘. 현재 페이지는 굵게 표시하고 링크는 빼 줘. |
| [#067](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#067) | **메가 메뉴** | Mega menu | 메인 메뉴에서 넓게 펼쳐져 그룹별 링크를 한눈에 보여 주는 패널 | 헤더의 '제품' 항목에 메가 메뉴를 달아 줘. 호버하면 0.25초 만에 전체 너비 패널이 내려오며 링크 3열과 이미지를 보여 주게 해 줘. |
| [#068](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#068) | **스텝 인디케이터** | Step indicator | 여러 단계로 이루어진 절차에서 현재 진행 위치를 보여 주는 표시기 | 가입 폼 위에 정보 입력, 확인, 결제, 완료 4단계 스텝 인디케이터를 넣어 줘. 완료된 단계는 체크 표시로 바꿔 줘. |
| [#069](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#069) | **스켈레톤 스크린** | Skeleton screen | 콘텐츠가 로딩되는 동안 실제 레이아웃을 닮은 회색 박스를 먼저 보여 주는 기법 | 목록이 로딩되는 동안 스켈레톤 스크린을 보여 줘. 콘텐츠 모양의 회색 블록 위로 0.9초마다 빛이 왼쪽에서 오른쪽으로 지나가게 해 줘. |
| [#070](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#070) | **스피너** | Spinner | 처리 중임을 알리는 회전하는 원형 로딩 아이콘 | 전송하는 동안 폼 위에 초당 한 바퀴 넘게 도는 스피너를 보여 주고, 완료되면 파란 체크로 바꿔 줘. |
| [#071](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#071) | **배지** | Badge | 아이콘 위에 숫자를 띄워 개수를 알려 주는 작은 원형 표식 | 헤더의 종 아이콘에 읽지 않은 수를 보여 주는 배지를 달아 줘. 숫자가 늘 때마다 0.3초씩 팝인 되고 열어 보면 사라지게 해 줘. |
| [#072](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#072) | **엠프티 스테이트** | Empty state | 표시할 데이터가 아직 없을 때 안내와 다음 행동을 보여 주는 화면 | 목록이 비어 있을 때 엠프티 스테이트를 띄워 줘. 선 아이콘, '아직 항목이 없습니다' 문구, 추가 버튼을 0.35초 동안 페이드인 해 줘. |

번호를 클릭하면 갤러리의 라이브 샘플이 열립니다. 개별 용어의 타이밍·이징 수치와 참고 코드: `api/v1/ko/e/<id>.txt` ([#049](../../api/v1/ko/e/049.txt)).

[전체 팩 목록](../README.md)
