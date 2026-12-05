# 인수 문서 — 통합 로봇 제어 허브

이 문서만 읽고도 다른 계정·새 세션에서 이어서 작업할 수 있게 유지한다. 작업이 끝날 때마다 갱신한다.

마지막 갱신: 2026-12-04 (SMARS·Otto·로봇 개·바이크 하드웨어 구조 등각투상 분해도 카드)

## 1. 한눈에 보기
- **목표:** 첫 화면을 4칸으로 나눠 로봇 4대(SMARS, Otto, 로봇 개, 셀프 밸런싱 바이크)의 생김새와 동작을 애니메이션으로 보여준다. 로봇을 고르면 기존 제어 웹으로 들어가고, "← 처음으로" 버튼이나 무입력 3분(+경고 15초) 뒤 로봇을 멈추고 첫 화면으로 돌아온다.
- **실행:** `start_hub.bat` 더블클릭 → `hub/serve.py`가 `http://localhost:8800/`을 띄우고 브라우저를 연다. Chrome/Edge를 쓴다(Web Bluetooth·Web Serial).
- **하네스:** 허브 작업은 `robot-hub-orchestrator` 스킬로 한다(`CLAUDE.md` 참고). 개별 로봇 기능 수정은 각 로봇 폴더의 하네스로 한다.

## 2. 현재 상태
| 항목 | 상태 |
| --- | --- |
| 하네스 구축(에이전트 5, 스킬 6) | 완료 |
| 로봇 4대 인벤토리 조사 | 완료 (`_workspace/01_inventory_*.json`) |
| 애니메이션 모듈 `hub/robots/*.js` | 완료 |
| 허브 셸 `index.html`, `hub/*`, `start_hub.bat` | 완료 |
| QA | 3회차 + 메인 재검증 완료, 남은 결함 없음 (`_workspace/05_qa_report.md`) |
| 허브 레포 | https://github.com/kgh-DaC/robot-hub (public), 로봇 4개 서브모듈 |
| 로봇 레포 공개 | lecture-SMARS·ottobot·robot-dog·self-balancing-bike_app 모두 public (2026-11-26) |
| GitHub Pages | https://kgh-dac.github.io/robot-hub/ 배포 완료(Actions 소스). index·제어 웹 4개·모듈 200 확인 |
| 로봇 변경 자동 반영 | `.github/workflows/pages.yml`: push·매시간·수동·repository_dispatch(robot-updated) 때 서브모듈을 각 레포 최신으로 올리고 재배포 |
| 실물 로봇 정지 시험 | 미시험 (사람이 해야 함) |
| 펌웨어 선택 업로드 | 완료(제어 화면 '펌웨어 업로드' 버튼, Web Serial+USB, AVR STK500·ESP32 esptool-js 0.7.1). 가짜 시리얼 시험만, **실물 업로드 미시험** |
| 펌웨어 자동 빌드 | `pages.yml` sync 잡: 서브모듈 갱신 → `tools/build_firmware.mjs`(스케치 폴더 커밋+빌드 설정 해시가 같으면 건너뜀) → `hub/firmware/` 커밋. 로컬은 `build_firmware.bat` |

## 3. 로봇별 정보 (자세한 근거는 `_workspace/01_inventory_*.json`)
| 로봇 | 폴더 / 레포 | 제어 웹 | 연결 | 허브가 쓰는 정지 방법 | 펌웨어 failsafe |
| --- | --- | --- | --- | --- | --- |
| SMARS | `smars_web` / kgh-DaC/lecture-SMARS (public) | `smars_web/twin/smars_console.html` | **BLE 기본**(Web Bluetooth, HM-10 계열 FFE0/FFF0/Nordic) / Web Serial 57600 (USB) / (블루투스 시리얼 HC-05는 2026-11-27 재추가 후 같은 날 다시 삭제) | `button.dp.stop[data-dir="S"]`에 **pointerdown** (click 안 됨) → `#btnDisconnect` | 600ms |
| Otto | `ottobot` / kgh-DaC/ottobot (public, 브랜치 `master`) | `ottobot/web/index.html` | BLE `OTTO2` (FFE0, notify FFE1, write FFE2) | `window.otto.link.stop()` 또는 `#btnStop` → `otto.link.disconnect()` | 1.5s |
| 로봇 개 | `robot_dog` / kgh-DaC/robot-dog (public, `main`) | `robot_dog/esp32-robot-dog-code-master/software/robot_control_web/index.html` (`robot_page.html`은 런처라 안 씀) | localhost에서는 USB 게이트웨이 모드(`api/*`), Wi-Fi 핫스팟 | `#stop` click | 1s 리스, 기울기 20° |
| 바이크 | `self-balancing-bike_app` / kgh-DaC/self-balancing-bike_app (public) | `self-balancing-bike_app/web/index.html` | BLE(FFE0/FFE1, Nordic UART) / Web Serial 9600 (USB·HC-05 블루투스 SPP) | `#estop` click (토글이라 `.active`면 건너뜀) → `#btnDisconnect` | 500ms |

## 4. 설계 핵심 (왜 이렇게 했는가)
- **태블릿(안드로이드 Chrome):** 카드마다 이 기기에서 되는 연결을 기능 감지(`'bluetooth'/'serial' in navigator`)로 표시. 로봇 개는 `localOnly`라 로컬 허브 밖에서는 iframe 대신 로봇 Wi-Fi 페이지(http://192.168.4.1) 안내(`offsite`)를 띄운다(https 허브에서 http 로봇 IP는 혼합 콘텐츠로 막힘). 안드로이드 뒤로 가기는 history 항목으로 잡아 "처음으로"와 같이 안전 정지 후 복귀, 당겨서 새로고침 차단(overscroll-behavior), 전체 화면 버튼.
- **SMARS BLE (2026-11-26):** 제어 웹에 '블루투스 BLE'(기본) 추가, 펌웨어는 그대로(BLE 모듈이 투명 UART). 이 PC의 `SMARS01`은 클래식(BTHENUM)으로 등록돼 있어, 모듈이 진짜 HC-05면 BLE 목록에 안 나온다 → BLE 모듈(HM-10 계열, Otto의 OTTO2와 같은 종류)로 바꾸면 태블릿에서도 쓸 수 있다. 실물 미확인.
- **로봇 폴더는 수정하지 않는다.** 각 폴더에 자기 하네스와 규칙이 있다(예: `smars_web/twin/` 수정 금지). 허브는 제어 웹을 iframe으로 그대로 띄운다.
- **로컬 서버(같은 출처)로 연다.** 그래야 허브가 iframe 안의 입력을 감지하고 정지 버튼을 대신 누를 수 있다. file://로 열면 "확인 모드"(5분마다 계속 사용 여부를 묻기)로 바뀌고, 복귀할 때 iframe 제거(연결 끊김)만 가능하다. 블루투스·시리얼 연결 자체는 file://에서도 된다(iframe `allow`를 `*`로 위임, 로봇 개는 새 탭).
- **로봇 개 API 프록시:** 로봇 개 페이지는 localhost에서 열리면 같은 출처 `api/`를 부른다. `hub/serve.py`가 이 요청을 USB 게이트웨이 `http://127.0.0.1:8787`로 넘긴다(환경변수 `ROBOTDOG_GATEWAY`로 변경). 게이트웨이(`usb_gateway.py`)를 먼저 켜야 USB 모드가 된다. localhost에서는 Web Serial 직접 연결 버튼이 숨겨진다.
- **복귀 순서:** 정지 명령 → (해제) → iframe 제거 → 첫 화면. 정지 방법은 `hub/robots.config.js`의 `stop.steps`에만 둔다.
- **애니메이션은 실제 구현된 동작만** 보여준다(인벤토리 근거 필수).

## 5. 다음 할 일
**[2026-12-04] 밸런싱 바이크 하드웨어 구조(분해도) 카드** — `self-balancing-bike_app/web` 핀 연결 카드 앞에 추가(`web/explode.js` 외부 스크립트, qa_test의 인라인 2개 규칙 유지). 부품 14개, 같은 방식(등각투상, 분해↔조립, 화살표 없음). 크기 근거 twin.js 근사·제작 PCB·`05.3D STL and Solidworks` STL(앞 포크·조향 서보 브래킷, rar 안 다른 STL은 파일 이름 인코딩 때문에 풀리지 않음). 같은 날 원본 프로젝트 remrc/Self-Balancing-Bike 사진 기준으로 형태 개선(초록 살 플라이휠·타워·앞 브래킷 위 조향 서보·깍두기 타이어). 3D 바이크(twin.js) 형상도 같은 구조로 교체(애니메이션 동작 그대로). 이어서 3D 플라이휠 상태별 회전(미리보기·균형 중 좌우 번갈아·회전 시 치우침, 캘리브레이션 필요 시 정지, 잔상, 상태 문구), 사용자 지적대로 배치 재구성: 나노 PCB는 바닥판 위 타워 뒤 낮게, 배터리는 뒷바퀴 옆 원통, **뒷바퀴는 360° 서보가 아니라 Nidec 24H + 벨트**(원본 remrc). 분해도·3D 모두 반영, 뒷바퀴 모터 브래킷도 추가해 push(86c7496)했으나, 2026-12-05 제작 PCB 확인(Nidec 커넥터는 FlyWheel 하나, 뒷바퀴는 Servo2 3핀 D10, 실물 배선·펌웨어도 서보) 후 사용자 확인으로 **뒷바퀴를 360° 서보로 되돌림**(Nidec·벨트·브래킷 삭제, 낮은 PCB·옆 배터리·플라이휠 회전은 유지). 이어서 사용자가 준 키트 판매 사진(AliExpress 1005008515714278) 기준으로 뒷바퀴 360° 서보를 바닥판 뒤 끝 세움 브래킷(⑮)에 세로로 달고 큰 풀리·벨트로 구동, 뒤 팔 길게, 뒤 위판 삭제, 배터리 바닥판 아래 원통 2개로 재구성(분해도·3D). 이 키트 사진의 플라이휠은 흰색이고 앞바퀴 모양도 다름(미반영). 커밋은 로컬. qa_test 608개 통과. **바이크 로컬 커밋들의 push·허브 서브모듈 갱신은 사용자 확인 대기.** 주의: 제작 PCB·현재 펌웨어·핀 카드는 뒷바퀴를 D10 Servo2(360° 서보)로 두고 있어 실제 바이크(Nidec 뒷바퀴)와 다름 — 핀 카드·펌웨어 정리 여부 사용자 확인 필요.

**[2026-12-04] 로봇 개 하드웨어 구조(분해도) 카드** — `robot_dog` 제어 웹(`esp32-robot-dog-code-master/software/robot_control_web/index.html`) 핀 연결 카드 앞에 추가(별도 `<script>`, `#dogXp`). SMARS·Otto와 같은 방식(등각투상, 분해↔조립, 번호 라벨, 화살표 없음), 왼앞 다리만 분해. `web_page.h` 재생성, 테스트 154개·컴파일 통과. 같은 날 Instructables "ESP32 Small Robot Dog" 사진 기준으로 형태 개선(타원 끝 판·베어링, ALPHA 서보 기어↔어깨 톱니, C자 브래킷, 꺾인 윗다리, 트러스 아랫다리). robot_dog `6bf0b23` push 완료, 허브 서브모듈 갱신. Wi-Fi 경로(로봇이 보내는 페이지) 반영은 펌웨어 업로드 필요.

**[2026-12-04] Otto 하드웨어 구조(분해도) 카드** — `ottobot/web` 핀 연결 카드 앞(`js/ui-explode.js`, 번들 재생성). 참고 `ottobot/ref/OttoDIYHumanoidmanual.pdf`. ottobot master d000e32 push, 허브 서브모듈 갱신 완료.

**[2026-12-04] SMARS 하드웨어 구조(분해도) 카드** — `smars_web/twin/smars_console.html` 핀 연결 카드 앞에 추가(등각투상도, 분해↔조립 전환, 부품 11개, 조립 순서, Instructables·Thingiverse 참고). smars_web main c7c3105 push, 허브 서브모듈 갱신 완료. 두 분해도 모두 방향 화살표 없음(사용자 요청).

**[진행 중 — 2026-12-01 저장] 로봇별 "내 코드" 시뮬레이션** (사용자 결정: Otto부터 하나씩, 단계마다 띄워서 확인 / 바이크는 넘어짐 물리 포함)
- 공용 엔진 원본: `smars_web/twin/web/arduino_sim.js` (브랜치 `feat/sim-my-code`). 로봇 저장소에는 복사본을 넣는다(첫 줄 주석에 원본 표시). 엔진을 고치면 원본 수정 → 복사 → `node smars_web/tools/test_arduino_sim.js`.
- 로봇별 설정은 `new Sim({ board, libs, robotName, baud, toneWarn, i2c, digital, analog, measure, pins, … })`. 예시는 `ottobot/web/js/ui-code.js`.
- ✅ SMARS: 코드 실행·멈춤·오류 검사·부저 소리·3D 바닥 칠하기 — main에 push(58b4850), 허브 서브모듈 갱신 → Pages 반영. M3 부저 교재 커밋도 push(a211b07)
- ✅ Otto: `feat/code-sim`을 master에 합쳐 push(339d547), 허브 서브모듈 갱신 → Pages 반영. 추가 수정(커밋 339d547): 데모 로봇+내 코드를 연결 방식 '시뮬레이션' 하나로 합치고 '가상 로봇 프로그램'(기본 펌웨어 / 내 코드)으로 고름(SMARS와 같은 방식), 코드 카드는 내 코드일 때만 3D 카드 위에 표시
- ⏭ 로봇 개(다음): ESP32(board 'esp32'), 서보 12개(`ESP32_ISR_Servo` — 엔진에 아직 구현 없음, LIB_DEFS에 헤더만), IMU, `WiFi`/`WebServer`는 흉내만(명령은 시리얼로). 제어 웹 `robot_dog/esp32-robot-dog-code-master/software/robot_control_web/index.html`의 시뮬레이터·관절 모형에 붙인다. robot_dog 하네스 규칙(세션 종료 시 `_workspace/HANDOFF.md` 갱신) 따름
- ⏭ 바이크: Nano, `ServoTimer2`(조향 A3·구동 D10), 플라이휠 모터 PWM, MPU6050(`Wire`, 엔진에 MPU6050Device 있음) + 역진자 물리, `self-balancing-bike_app/web/twin.js`에 붙인다
- 확인 서버: `python -m http.server 8811 -d smars_web`(SMARS `twin/smars_console.html`), `python -m http.server 8812 -d ottobot/web`(Otto)
- 정해야 할 것: 볼앤빔 저장소 동기화 파일 3개 커밋 여부, 각 시뮬레이션 브랜치를 main/master에 합칠지

0. 펌웨어 업로드 실물 확인: SMARS CH340이 115200(Uno 부트로더) 업로드 되는지, Otto 30,558B(한도 30,720B, 여유 162B) 부팅, 로봇 개 ESP32 자동 리셋(안 되면 BOOT 버튼)·설정 유지, 바이크(Nano 확인, 부트로더 신형/구형 자동 재시도)·HC-05(D0/D1) 단 채 업로드 가능 여부. GitHub Actions 첫 빌드 결과 확인.
1. Pages에서 Chrome/Edge로 4대 제어 화면을 열어 보고(BLE·Web Serial 권한 요청), 로봇 개는 로컬 허브로 쓴다.
2. 갤럭시 탭 실기기 확인: Chrome으로 온라인 허브 → 오토봇·바이크 BLE 연결, 뒤로 가기 제스처 시 정지·복귀, 로봇 개 Wi-Fi 안내 흐름. 삼성 인터넷은 Web Bluetooth 없을 수 있음.
3. 사람이 실물로 시험: 로봇별로 연결 → 움직이는 중 "← 처음으로" → 실제로 멈추는지. 무입력 3분 자동 복귀, 키오스크 터치스크린에서 경고창 탭 시 아래 버튼이 눌리지 않는지도 확인.
4. (선택) 로봇 레포 push 즉시 반영: 각 로봇 레포에 robot-hub로 `repository_dispatch`(type `robot-updated`)를 보내는 워크플로 + PAT 시크릿 추가. 로봇 폴더 수정이라 각 로봇 하네스에서 한다.

## 6. 미해결·주의
- 로봇 레포 변경은 **push된 커밋만** Pages에 반영된다(최대 1시간 지연). 로컬 허브는 폴더를 직접 띄우므로 즉시 반영. 로봇에 새 동작이 생기면 첫 화면 애니메이션은 자동으로 안 바뀐다(인벤토리·애니메이터 재실행).
- Pages(https)에서는 로봇 개 USB 모드(serve.py 프록시 필요)가 안 되고, Wi-Fi 모드도 혼합 콘텐츠(https→http) 차단으로 안 될 가능성이 높다. 로봇 개는 로컬 허브로 쓴다.
- 예약 워크플로는 레포에 60일간 활동이 없으면 GitHub가 멈춘다.
- `robot_dog/tools/servoInitPose/web_control.ino:78`의 로봇 핫스팟 고정 비밀번호(약한 숫자열)는 사용자 승인 하에 public으로 공개됐다. 바꾸려면 로봇 개 하네스에서 펌웨어 값을 바꾼다.
- ottobot·robot_dog에 커밋 안 된 변경이 있다(각 로봇 작업자의 진행 중 작업). 레포에는 올라가지 않았다.
- 로봇 개: 좌/우가 제자리 회전인지 곡선 보행인지 실물 확인 필요. 기존 보드 I2C SCL(GPIO22) 문제로 IMU 미검출.
- Otto: 초음파 센서 무응답, 하드웨어 시험 진행 중.
- SMARS·바이크의 블루투스 모듈은 **클래식 HC-05**(ZS-040 보드, EN 핀·버튼)라 BLE 목록에 안 나온다(Otto는 BLE). 갤럭시 탭에서는 페어링 후 Web Serial(안드로이드 Chrome 137+)로 연결하게 고쳤으나 **태블릿 실물 미시험**. 안 되면 HM-10/AT-09(CC2541) BLE 모듈로 교체(배선 같음, 펌웨어 변경 없음, AT로 9600 설정).

## 7. 파일 지도
```
통합/
├── index.html, start_hub.bat          허브 진입·실행기
├── hub/  hub.js hub.css robots.config.js serve.py robots/{smars,ottobot,robotdog,bike}.js
├── CLAUDE.md                           하네스 호출 조건·변경 이력
├── HANDOFF.md                          이 문서
├── .claude/agents/, .claude/skills/    하네스 (오케스트레이터: robot-hub-orchestrator)
├── _workspace/                         중간 산출물(인벤토리, 보고서) — git 제외
└── smars_web/ ottobot/ robot_dog/ self-balancing-bike_app/   로봇별 독립 저장소
```

## 8. 변경 기록
| 날짜 | 내용 |
| --- | --- |
| 2026-11-25 | 하네스 구축, 인벤토리 4대, ottobot·robot-dog private 레포 게시, 허브 제작 시작 |
| 2026-11-26 | QA 3회차(결함 #6·#9 수정, #10 터치 관통 수정·재검증), robot-hub public 게시·서브모듈 4개, 로봇 레포 3개 public 전환, Pages(Actions)+서브모듈 자동 최신화 워크플로 추가 — 첫 배포는 GitHub 장애로 실패 |
| 2026-11-26 | Pages 배포 실패 원인: GitHub 장애 + 구버전 액션(deploy-pages@v4·upload-pages-artifact@v3에서 artifact 조회 실패). configure-pages@v6·upload-pages-artifact@v5·deploy-pages@v5로 올려 배포 성공. README 추가 |
| 2026-11-26 | 갤럭시 탭 대응(카드별 연결 가능 표시, 로봇 개 offsite 안내, 뒤로 가기=안전 복귀, 새로고침 방지, 전체 화면, 세로 2x2). 태블릿 에뮬레이션으로 로컬·Pages 검증 |
| 2026-11-26 | (ottobot 폴더 작업) Otto 제어 웹 하단에 핀 연결 카드 추가(`ottobot/web/js/ui-pins.js`). ottobot에서 커밋·push해야 Pages에 반영 |
| 2026-11-26 | (ottobot 폴더 작업) 멈춰 있을 때 터치 → 기쁨 제스처 + HELLO(펌웨어·웹·데모). 펌웨어 업로드 대기, 허브 첫 화면 애니메이션은 그대로 |
| 2026-11-26 | BAT 없이(index.html 더블클릭, file://) 블루투스·시리얼: iframe 권한 정책 'src'가 불투명 출처(null)와 맞지 않아 막혀 있었음 → file://에서 `allow="bluetooth *; serial *; usb *"`. 로봇 개는 iframe 안이면 연결 카드를 숨겨 `fileOffsite`(새 탭 직접 열기) 추가. 안내 문구·README·hub-shell 스킬 갱신. 헤드리스 Edge로 file://·Pages 모두 4개 iframe serial/bluetooth 허용 확인, check_hub 123/123. 같은 날 Otto 펌웨어(터치 인사) COM10 업로드·부팅·PING 확인 |
| 2026-11-26 | 첫 화면 왼쪽 위에 학교 로고(`hub/img/logo.png`, ball_and_beam 교재 웹과 같은 파일) + 'Dept. Mechanical System', '로봇을 선택하세요' 문구 삭제. 폭 1000px 이하에서는 로고 줄이 제목 위로. check_hub 124/124, 1600×900·800×1280 캡처 확인. Otto 터치 인사는 사용자 요청으로 '기쁨 제스처 → HELLO → 원위치'로 되돌려 재업로드 |
| 2026-11-26 | push: ottobot `ece9b4a`(터치 인사·핀 카드·그동안 커밋 안 된 BLE/펌웨어 작업 포함), robot-hub `8e93517`. Pages 첫 배포는 GitHub 일시 오류(deploy 단계)로 실패 → 수동 실행으로 성공, 로고·hub.js·ottobot 번들 200 확인. robot_dog 미커밋 작업은 건드리지 않음 |
| 2026-11-26 | 상태 점검: Pages 예약 배포 성공·주요 파일 200, 로봇 레포 4개 모두 public 확인 → 3절 표의 private 표기 정정. 남은 일은 실물·실기기 시험(사람)과 로봇 레포 dispatch(로봇 하네스) |
| 2026-11-26 | **펌웨어 선택 업로드**: 로봇 제어 화면 상단 '펌웨어 업로드' → 덮어쓰기 경고 → 안전 정지·iframe 제거 → 포트 선택 → 쓰기·검증 → iframe 재로드. 펌웨어(제어 웹 항목 전부 지원): smars `twin/smars_firmware`(uno), ottobot `firmware/otto_fat`(uno=Optiboot, 한도 30,720B), robotdog `tools/servoInitPose`(esp32, robot_dog_esp32 아님), bike `03.Firmware/self_balancing_bike`(nano 가정, ServoTimer2는 bike `_workspace/lib`). 무입력 타이머는 실제 쓰기 중에만 멈춤(QA #11 수정). CI 자동 빌드. 시험: test_stk500 27/27, flow_firmware 46/46, check_hub 163/163. ESP32 링커가 한글 경로에서 실패 → 빌드 폴더는 %TEMP%
obot-hub-fwbuild |
| 2026-11-26 | SMARS 제어 웹에 블루투스 BLE(기본) 추가(smars_web 폴더, 사용자 승인으로 twin/ 1회 예외), 허브 smars connection ['ble','serial']. 첫 화면 전체 화면 버튼을 첫 줄 오른쪽으로 |
| 2026-11-26 | CI 펌웨어 빌드 실측: 수동 실행 옵션 `force_firmware` 추가 → Actions에서 4대 모두 빌드 성공(smars 10,930B, ottobot 30,558/30,720B, robotdog 1,142,559B, bike 10,762B), 봇 커밋 584fe8b, Pages 배포 성공. 이후 로봇 소스(스케치 폴더) 커밋이 바뀔 때만 자동 재빌드 |
| 2026-11-26 | 바이크 보드 Nano 확인(사용자). 바이크 제어 웹 하단에 핀 연결 카드 추가(self-balancing-bike_app `ff879cb`, PCB 회로도 `Downloads/새 폴더/open source balance bike/04.SCH/SCH.pdf` 기준). 확인된 펌웨어↔PCB 차이: 배터리 분배 전압은 PCB A0인데 원본 코드는 A7(현 펌웨어는 미사용), D10은 PCB에서 360° 뒷바퀴 서보, D5(DIRM) 커넥터 없음 |
| 2026-11-26 | 바이크 핀 카드 정정: 제작 PCB 레포 `kgh-DaC/self-balancing-bike_pcb`(private) 기준. FlyWheel 1 VIN(나노 쪽) … 8 B로 원본 SCH와 반대, 엔코더 A=D3·B=D2, U2 TPS563201 3A, 역접속 보호 없음. 이전 카드의 FlyWheel 번호·엔코더 A/B는 틀렸었음 |
| 2026-11-26 | 바이크 핀 카드: 나노 그림 옆에 제작 PCB 윗면 그림(실척, 커넥터 핀 번호·신호) 추가 |
| 2026-11-26 | 바이크 핀 카드: 별도 나노 그림 삭제(사용자 요청), PCB 윗면 그림 하나로 표시 |
| 2026-11-26 | SMARS 콘솔 '블루투스 COM (HC-05)' 연결 방식 삭제(smars_web, 사용자 요청). 허브 config 주석·README 맞춤 |
| 2026-11-26 | 3D 형상 추가: Otto(ottobot `f56c9fa`, ui-twin.js — 보낸 명령으로 다리 진동자 근사·팔·LED, 텔레메트리로 기울기·거리·터치·넘어짐) + 카드 블록(메이슨리) 배치(layout.js). 바이크(`3b28e28`, web/twin.js — 보낸 조향·속도로 바퀴·이동 근사, 연결·캘리브레이션으로 플라이휠·표시등). 둘 다 SMARS와 같은 three.js 로컬 묶음(web/vendor). 헤드리스 시험 콘솔 오류 0. 실물 대조(Otto 팔 드는 방향) 필요 |
| 2026-11-26 | SMARS 콘솔 제목 → 학습 페이지(lecture-SMARS lesson.html) 새 탭 링크(smars_web) |
| 2026-11-27 | 바이크 3D 창 축소, 조이스틱을 3D 오른쪽에(설정 카드는 넓은 화면에서 그 오른쪽, 좁으면 아래) |
| 2026-11-27 | Otto 3D 머리 터치 센서 누르기(ottobot `9a06f02`). 로봇 개 Pages '로봇 페이지 열기' 빈 화면 보고: 192.168.4.1은 로봇 Wi-Fi(RobotDog-XXXX, AP 고정 IP) 안에서만 응답 → 다른 Wi-Fi에서 열면 빈 화면 로딩. 이 PC 스캔에서 RobotDog SSID 안 보임(로봇 꺼짐/범위 밖 추정). 안내 문구(단계·빈 화면 원인·인터넷 끊김·USB 로컬 허브 대안) 보강 |
| 2026-11-27 | 로봇 개 온라인 허브: Pages에서 192.168.4.1 새 창 대신 **허브 창(iframe)에서 제어 페이지**를 열도록(`hostedOk`). 제어 페이지(robot_dog `4fc1147`)가 https 사본을 file:// 처럼 다뤄 USB 직렬(브라우저)·Wi-Fi(로봇 페이지 새 탭)·**시뮬레이터(새로 추가)**·연결 끊기를 보여 줌. web_page.h 재생성 → CI가 로봇 개 펌웨어를 다시 빌드함(로봇 재업로드는 안 함) |
| 2026-11-27 | 갤럭시 탭에서 SMARS·바이크 HC-05 연결: 두 제어 웹의 Web Serial `requestPort`에 SPP(`allowedBluetoothServiceClassIds`) 추가. SMARS 콘솔에 '블루투스 시리얼 (HC-05)' 방식 재추가(smars_web), 바이크 안내·미지원 문구 수정(self-balancing-bike_app). 허브 iframe은 이미 `allow=serial`. check_hub 163/163, 실물 미시험 |
| 2026-11-27 | SMARS 콘솔(smars_web 99b950b): '블루투스 시리얼 (HC-05)' 다시 삭제, 연결 카드를 학습 페이지 링크 바로 아래로, 핀 연결을 L298P 쉴드 단자 중심 개념도·표(단자별 우노 핀)로. BT 표기 A1(아두이노 TX)/A0(아두이노 RX)은 **표시만**(펌웨어는 RX=A1, TX=A0 — 실물 확인 필요). 정지 선택자(`#btnDisconnect`, `button.dp.stop`) 그대로, check_hub 163/163 |
| 2026-11-27 | Otto 제어 웹(ottobot 001cfa9) 핀 연결 카드: 아두이노 나노 확장 쉴드 그림(ref/led matrix 회로도.jpg 배치, 위 디지털·아래 아날로그 G·V·S 열, RX TX·I2C 헤더, 부품 블록→헤더 연결선) + 표 '쉴드 단자' 열. 핀 번호 변경 없음. bundle --check 일치, 렌더 콘솔 오류 0, check_hub 163/163 |
| 2026-11-28 | Otto 핀 연결 그림(ottobot ca6b11d): 위쪽 부품 블록을 헤더 순서(D13→D2: 부저·BLE·초음파·팔·다리)로, 블록 안 선 출발점도 핀 번호 순 → 연결선 꼬임 없음. 깃허브 페이지는 001cfa9부터 이미 새 그림이 배포돼 있었음(안 보이면 Ctrl+F5) |
| 2026-11-28 | Otto 핀 연결 그림: 아날로그 쪽 연결선 끝을 S 칸으로(ottobot 서브모듈 갱신) |
| 2026-11-28 | 로봇 개 제어 웹 핀 연결 카드를 메인 보드(hardware/pcb robotdog_main) 기준 그림 + 표 '기판 단자' 열로 (robot_dog ed2fd30). 핀 번호 변경 없음, robot_dog 테스트 153개 통과, web_page.h 재생성(펌웨어 업로드 안 함) |
| 2026-11-28 | 폴더 정리(git 제외 파일만): `_workspace/` QA 캡처(png)·qa_dom.html·anim_preview.html·일회용 시험 스크립트(datacheck, qa_full, qa_fw_*) 삭제(인벤토리 JSON·01~05 보고서는 유지), `.fwbuild/build`(빌드는 %TEMP% 사용, 옛 산출물)·`.fwbuild/smars.json` 삭제. `.fwbuild/arduino-user`(라이브러리)·`tools/vendor-esptool/node_modules`는 재빌드용으로 유지. 로봇 폴더는 손대지 않음 |
| 2026-11-28 | SMARS 제어 웹 핀 연결(smars_web twin/smars_console.html): 쉴드 bluetooth 헤더를 D0·D1·미사용으로, HC-05는 A0·A1 직접 연결로 그림·비고 수정. check_hub 163/163 |
| 2026-11-28 | SMARS M6 블루투스에 HC-05 RXD 분압(1kΩ·2kΩ) 이유·회로도 추가(smars_web a1/a1.js) |
| 2026-11-28 | 커밋·푸시: smars_web dc561eb(핀 연결 카드·M6 분압), 볼앤빔 main 79b11fb(같은 a1.js — LESSON_SYNC_TOKEN 시크릿이 없어 CI 자동 동기화가 건너뛰어져 직접 푸시). CLAUDE.md에 언어 규칙(설명은 한글로) 추가. 볼앤빔 로컬은 zealous-mendel 브랜치에 같은 a1.js 변경이 미커밋으로 남아 있음 |
| 2026-11-28 | 이어서 정리: ottobot e42b002·robot_dog b35268b `.gitignore` 보강(빌드 산출물·node_modules·_workspace/qa_tmp), robot_dog 빌드 폴더 2개(약 127MB)·__pycache__·.pytest_cache와 ottobot 업로드 로그 삭제, 바이크 680abfa bike-protocol 서술 수정(9600·failsafe 있음·HC-05). 허브 `.gitignore`에 `smars/`(원본 SMARS 폴더) 추가. 미해결 목록에서 두 항목 제거 |
| 2026-11-28 | 버그 수정(robot_dog e0458cd): start_hub.bat(localhost:8800) 허브 창 안에서 로봇 개 제어 페이지의 연결 카드·핀 연결 카드가 숨던 문제. 원인 `nested = framed && !isFile`(로봇 자체 사본이 Wi-Fi 창 안에 있을 때만 숨기려던 조건이 localhost 사본까지 잡음) → `&& !onGateway` 추가. tests/page_harness.js `hub` 모드와 시험 1개 추가, web_page.h 재생성, robot_dog 시험 154개 통과. CI가 로봇 개 펌웨어 재빌드(로봇 재업로드 불필요) |
| 2026-11-30 | smars_web 207324f: lesson.html M0 "③ 바이브코딩이란?"을 프롬프트·컨텍스트·하네스·루프 엔지니어링 개념 소개로 교체, M0 체크리스트 문구 "바이브코딩을 이해하고 프로그램을 실행할 수 있다"로 수정, push(GitHub Pages lecture-SMARS 반영). 허브 서브모듈 포인터 갱신 |
| 2026-11-30 | smars_web: M0 카드·모듈별 코드 검사표 펼침에 "코드 검사표" 설명 추가, push(GitHub Pages 반영). 허브 서브모듈 포인터 갱신 |
| 2026-11-30 | smars_web: 시뮬레이션 "내 코드"(바이브코딩 .ino를 브라우저에서 실행해 3D 트윈으로 확인) 구현. **검토 대기** — smars_web 로컬 브랜치 `feat/sim-my-code`(4c372b8)에만 있고 main·원격 미반영, 허브 서브모듈 포인터도 그대로. 자세한 내용은 smars_web/HANDOFF.md "다음 할 일 0" |
| 2026-11-30 | smars_web 시뮬레이션 보강(연결 유지 코드 실행·멈춤, 실행 전 오류 검사, 부저 소리, 3D 바닥 칠하기로 라인 센서 시험). `feat/sim-my-code` 브랜치 위 **미커밋·검토 대기**, 허브 서브모듈 포인터 그대로. 확인용 로컬 서버: smars_web에서 `python -m http.server 8811` → http://127.0.0.1:8811/twin/smars_console.html |
| 2026-11-30 | smars_web M3 부저 교재 보강(끄기 명령 0, 경보 5회 후 끝) main 커밋 a7f6a6d, push·서브모듈 갱신 안 함. 볼앤빔 쪽 동기화 파일 미커밋 |
| 2026-12-01 | 로봇 3대 "내 코드" 시뮬레이션 작업 시작(사용자 결정: Otto부터 하나씩, 바이크는 넘어짐 물리 포함). 공용 엔진 원본 = smars_web `twin/web/arduino_sim.js`(feat/sim-my-code, 미커밋), 각 로봇 저장소에 복사. **Otto 완료(미커밋)**: ottobot `web/js/ui-code.js`·`arduino_sim.js`, ui-twin 직접 모드. 확인 서버 `python -m http.server 8812 -d ottobot/web`. 다음: 로봇 개(ESP32, 서보 12개, WiFi 흉내) → 바이크(MPU6050·역진자 물리) |
| 2026-12-01 | Otto 시뮬레이션 통합(연결 방식 '시뮬레이션' + 가상 로봇 프로그램 기본 펌웨어/내 코드, 코드 카드는 내 코드일 때만 3D 위) — ottobot master 339d547 push, 허브 서브모듈 갱신·push로 Pages 재배포 |
| 2026-12-01 | SMARS 시뮬레이션 '내 코드'를 lecture-SMARS main에 push(58b4850, 엔진 시험 ALL PASS), 허브 서브모듈 갱신·push로 Pages 재배포. M3 부저 교재 커밋은 제외(로컬 main a211b07, push 여부 미정) |
| 2026-12-01 | SMARS M3 부저 교재(끄기 명령 0, 경보 5회 후 끝) push(a211b07, 원래 a7f6a6d), 허브 서브모듈 갱신 |
| 2026-12-01 | SMARS 3D 라인 센서를 뒤쪽(초음파 반대편)으로 이동, SMARS·Otto 시뮬레이션 프로그램 기본값을 열 때마다 기본 펌웨어로 — smars_web d887248, ottobot b9dcbd6 push, 허브 서브모듈 갱신 |
| 2026-12-02 | SMARS 교재 설명 추가: M1 220Ω 이유(옴의 법칙), M4 ÷58 이유, M6 보레이트 개념 — smars_web 2bc7547 push(볼앤빔 ball-and-beam zealous-mendel 12540c9 push), 허브 서브모듈 갱신 |
| 2026-12-06 | 로봇 개 메인 보드 PCB v3: 1차 제작 기판에서 뒤집혀 달린 MPU9250·INA219·Mini360(PS1, PS3)를 부품 면이 위로 오게 풋프린트·배선 수정, DRC 통과 — robot_dog 8050592~c4313e0 push, 허브 서브모듈 갱신·push. 웹 핀 카드 그림도 v3로 고침(펌웨어 미업로드) |
| 2026-12-06 | 로봇 개 새 보드(Wi-Fi `RobotDog-BA6D`, 공장 AT 펌웨어 구성이던 보드)에 펌웨어 c4313e0 전체 쓰기(네 조각) 후 정상 부팅, PCB에서 I2C 0x40·0x68 확인 — robot_dog f540977(미push). 새 보드라 서보 보정·IMU 영점·축 설정 다시 필요 |
