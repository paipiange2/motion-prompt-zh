<!-- tools/build.mjs가 meta.json에서 생성한 파일입니다. 수정하려면 이 파일이 아니라 meta.json을 편집하세요. -->

# 카메라 워크와 전환

24 개 용어 · #025–048 · 팩 `camera` · 언어: [English](README.md) / [Español](README.es.md) / [日本語](README.ja.md) / [简体中文](README.zh-Hans.md) / [繁體中文](README.zh-Hant.md)

원하는 이름을 찾았다면 그대로 AI에게 말해 보세요. 길이, 강도, 움직일 대상을 덧붙이면 의도에 더 가까워집니다.

![카메라 워크와 전환 — 샘플](../../assets/preview-camera.gif)

## 카메라 움직임

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#025](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#025) | **팬** | Pan | 카메라 위치는 고정한 채 좌우로 회전하는 움직임 | 카메라 위치는 고정하고 5초 동안 도시 스카이라인을 왼쪽에서 오른쪽으로 천천히 팬해 줘. |
| [#026](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#026) | **틸트** | Tilt | 카메라 위치는 고정한 채 위아래로 각도를 움직이는 기법 | 인물의 발끝에서 시작해 탑 꼭대기까지 천천히 위로 틸트해 줘. |
| [#027](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#027) | **돌리 인** | Dolly in | 카메라 자체를 피사체 쪽으로 물리적으로 가까이 이동시키는 기법 | 줌하지 말고 카메라를 직접 움직여서 그녀의 얼굴 쪽으로 천천히 돌리 인 해 줘. |
| [#028](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#028) | **줌 인** | Zoom in | 카메라는 멈춘 채 렌즈 배율로 화면을 확대하는 기법 | 카메라는 움직이지 말고 3초 동안 창가의 인물을 향해 줌 인 해 줘. |
| [#029](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#029) | **트래킹 샷** | Tracking shot | 움직이는 피사체와 함께 카메라도 나란히 이동하며 촬영하는 기법 | 걷고 있는 인물의 옆모습을 같은 속도로 따라가며 트래킹 샷으로 찍어 줘. |
| [#030](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#030) | **오빗 (아크 샷)** | Orbit (Arc shot) | 카메라가 피사체 주위를 원형 궤도로 돌며 촬영하는 기법 | 서 있는 인물을 화면 가운데에 두고 주위를 반 바퀴 도는 오빗 샷으로 찍어 줘. |
| [#031](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#031) | **크레인 업** | Crane up | 카메라 자체를 높은 곳으로 들어 올리는 움직임 | 눈높이에서 시작해 마을 전체가 내려다보일 때까지 카메라를 크레인 업 해 줘. |
| [#032](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#032) | **돌리 줌 (버티고)** | Dolly zoom (Vertigo) | 피사체 크기는 유지하면서 배경의 원근감만 왜곡시키는 기법 | 그가 진실을 깨닫는 순간 얼굴에 돌리 줌을 걸어 줘. 얼굴 크기는 그대로 두고 배경만 멀어지게 해 줘. |

## 촬영 기법 및 시간 연출

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#033](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#033) | **랙 포커스** | Rack focus | 가까운 물체와 먼 물체 사이로 초점을 부드럽게 옮기는 기법 | 1초 동안 앞쪽 컵에서 뒤쪽 인물로 랙 포커스해 줘. |
| [#034](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#034) | **핸드헬드** | Handheld | 카메라를 손으로 들고 찍은 듯 미세하고 불규칙한 흔들림을 주는 기법 | 걷는 인물 뒤를 따라가는 핸드헬드 샷으로 해 줘. 흔들림은 살짝만 넣어 줘. |
| [#035](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#035) | **FPV 드론 샷** | FPV drone shot | 1인칭 시점으로 공간을 빠르고 역동적으로 날아 통과하는 기법 | 나무 사이를 빠져나와 강 위로 날아가는 FPV 드론 샷으로 만들어 줘. |
| [#036](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#036) | **더치 앵글** | Dutch angle | 카메라를 옆으로 기울여 수평선이 대각선이 되게 만드는 구도 | 불안한 분위기가 느껴지도록 약 15도 기울인 더치 앵글을 써 줘. |
| [#037](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#037) | **슬로 모션** | Slow motion | 움직임을 실제보다 느린 속도로 재생하는 기법 | 물보라가 튀는 순간을 슬로 모션으로 보여 줘. |
| [#038](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#038) | **스피드 램프** | Speed ramp | 한 컷 안에서 재생 속도를 부드럽게 변화시키는 기법 | 점프 장면에 스피드 램프를 넣어 줘. 일반 속도로 가다가 정점에서 느려지고 다시 원래 속도로 돌아오게 해 줘. |
| [#039](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#039) | **타임랩스** | Time-lapse | 몇 시간에 걸친 변화를 몇 초로 압축해 빠르게 보여 주는 기법 | 도시가 해 질 녘에서 밤으로 넘어가며 불빛이 켜지는 모습을 타임랩스로 보여 줘. |
| [#040](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#040) | **프리즈 프레임** | Freeze frame | 움직이던 화면을 특정 순간에 정지시켜 잠시 멈추는 기법 | 그녀가 뒤돌아보는 순간 1초 동안 프리즈 프레임으로 멈추고 이름을 띄워 줘. |

## 전환 (트랜지션)

| 번호 | 이름 | 영문명 | 한 줄 설명 | AI 요청 예시 |
|---|---|---|---|---|
| [#041](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#041) | **점프 컷** | Jump cut | 같은 구도를 유지한 채 중간 시간을 과감히 잘라 건너뛰는 편집 | 같은 구도의 점프 컷으로 준비 과정을 빠르게 건너뛰어 줘. |
| [#042](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#042) | **매치 컷** | Match cut | 닮은 모양이나 동작을 연결 고리로 삼아 두 장면을 이어 붙이는 편집 | 둥근 커피잔에서 같은 위치의 보름달로 매치 컷 전환해 줘. |
| [#043](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#043) | **휩 팬** | Whip pan | 카메라를 아주 빠르게 옆으로 휘둘러 모션 블러 속에서 다음 컷으로 넘기는 전환 | 오른쪽으로 휩 팬해서 다음 장소에 착지하게 연결해 줘. |
| [#044](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#044) | **크로스 디졸브** | Cross dissolve | 앞 장면이 서서히 사라지며 다음 장면과 겹쳐 바뀌는 전환 | 아침 방에서 밤이 된 같은 방으로 1초 동안 크로스 디졸브로 넘어가 줘. |
| [#045](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#045) | **와이프** | Wipe | 움직이는 경계선이 화면을 밀어내며 다음 장면으로 교체하는 전환 | 왼쪽에서 오른쪽으로 와이프해서 다음 장면으로 전환해 줘. |
| [#046](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#046) | **스매시 컷** | Smash cut | 분위기가 정반대인 장면으로 예고 없이 뚝 잘라 전환하는 편집 | 조용한 침실에서 시끄러운 교차로로 스매시 컷으로 확 넘겨 줘. |
| [#047](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#047) | **J-컷** | J-cut | 다음 장면의 소리가 화면보다 먼저 들리기 시작하는 편집 기법 | J-컷으로 바다 화면이 나오기 전에 다음 장면의 파도 소리를 먼저 들려 줘. |
| [#048](https://paipiange2.github.io/motion-prompt-zh/?lang=ko#048) | **L-컷** | L-cut | 화면이 바뀐 뒤에도 이전 장면의 소리가 잠시 이어지는 편집 기법 | L-컷으로 그녀의 목소리는 계속 들리게 두고 화면만 듣는 사람 얼굴로 넘겨 줘. |

번호를 클릭하면 갤러리의 라이브 샘플이 열립니다. 개별 용어의 타이밍·이징 수치와 참고 코드: `api/v1/ko/e/<id>.txt` ([#025](../../api/v1/ko/e/025.txt)).

[전체 팩 목록](../README.md)
