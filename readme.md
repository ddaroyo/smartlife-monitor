# Smart Life 실시간 온습도 모니터링 대시보드 (다중 센서 · 24시간 자동 누적)

Tuya Cloud(Smart Life) 무선 온습도 센서 3대(**보관실 · 시험실1 · 시험실2**)의 데이터를 실시간으로 통합 모니터링하고, **Google Apps Script + Google Sheets**를 연동해 브라우저를 꺼두어도 24시간 자동으로 온습도 이력을 영구 누적하는 경량 IoT 웹 대시보드입니다.

---

## 1. 주요 기능

* **3개 구역 통합 모니터링 (Master-Detail UI)**
  * 상단 요약 카드에서 **보관실(`storage`) · 시험실1(`lab1`) · 시험실2(`lab2`)**의 현재 온도·습도·쾌적도를 한눈에 비교할 수 있습니다.
  * 원하는 구역 카드를 클릭하면 하단의 KPI 지표, 이중 축(Dual-Axis) 라인 차트, 최근 수신 로그가 해당 구역 기준으로 즉시 전환됩니다.
* **환경 지표 자동 분석**
  * 기상청 공식 **불쾌지수(DI)** 및 Magnus-Tetens 공식 기반 **이슬점(Dew Point)** 자동 계산
  * 구역별 금일 최저/최고 온습도 및 직전 대비 변화량 표시
* **24시간 무인 자동 수집 및 과거 기록 복원**
  * Google Apps Script 시간 기반 트리거(1시간 주기)가 Render 서버를 깨워 구글 스프레드시트(`온습도기록`)에 자동 저장합니다.
  * 대시보드에서 `실제 FastAPI 서버 연동` 모드로 전환하면 누적된 과거 기록(기본 최근 25건)을 불러와 차트와 로그를 복원한 뒤 실시간 수치를 이어서 표시합니다.
* **운영 편의 및 데이터 내보내기**
  * `시뮬레이션 모드` ↔ `실제 FastAPI 서버 연동` 실시간 전환 (모드 전환 시 데이터 혼선 방지를 위해 기존 차트/통계 자동 초기화)
  * 갱신 주기 선택(10초 ~ 2시간, 기본 1시간), 전체 즉시 갱신, 일시정지/재개
  * 3개 구역 전체 누적 로그 **엑셀 한글 호환(UTF-8 BOM) CSV 내보내기**

---

## 2. 시스템 아키텍처

```text
[Smart Life 무선 온습도 센서 3대] (보관실 · 시험실1 · 시험실2)
               │
               ▼
     [Tuya Cloud OpenAPI]
               │
               ▼
   [Render: FastAPI (main.py)] ◄──── 1시간마다 자동 수집 (collectSensorData) ────┐
      │                ▲                                                        │
      │ /api/sensors   │ /api/history (최근 N건 조회)                            │
      ▼                │                                                        │
[웹 대시보드 (index.html)]             [Google Apps Script (apps_script.gs)] ───┘
                                                        │
                                                        ▼
                                       [Google Sheets (온습도기록)]
```

---

## 3. 프로젝트 파일 구성

| 파일명 | 역할 |
| :--- | :--- |
| `main.py` | FastAPI 백엔드 서버 (대시보드 서빙, Tuya API 다중 센서 조회, 토큰 자동 갱신, 구글 시트 이력 프록시) |
| `index.html` | 단일 파일 프론트엔드 대시보드 (Tailwind CSS + Chart.js + Vanilla JS) |
| `apps_script.gs` | 구글 스프레드시트 24시간 자동 수집 트리거 및 누적 기록 조회용 웹 앱 API 스크립트 |
| `requirements.txt` | Python 의존성 패키지 목록 (`fastapi`, `uvicorn`, `tuya-connector-python` 등) |

---

## 4. 백엔드 설정 및 API 명세 (`main.py`)

### Render 환경 변수 (`Environment`)

| 변수명 | 필수 여부 | 설명 |
| :--- | :---: | :--- |
| `ACCESS_ID` | 필수 | Tuya Developer Platform 프로젝트 Access ID |
| `ACCESS_SECRET` | 필수 | Tuya Developer Platform 프로젝트 Access Secret |
| `DEVICE_ID_STORAGE` | 선택 | 보관실 온습도 센서 Device ID |
| `DEVICE_ID_LAB1` | 선택 | 시험실1 온습도 센서 Device ID *(미설정 시 기존 `DEVICE_ID` 자동 참조)* |
| `DEVICE_ID_LAB2` | 선택 | 시험실2 온습도 센서 Device ID |
| `GAS_WEBAPP_URL` | 선택 | Google Apps Script 웹 앱 배포 URL (`.../exec`) |

### 주요 API 엔드포인트

* `GET /` : 웹 대시보드(`index.html`) 반환
* `GET /api/sensors` : 3개 구역(`storage`, `lab1`, `lab2`)의 실시간 온습도 일괄 조회 (토큰 만료 `code: 1010` 감지 시 자동 재발급)
* `GET /api/sensor` : 시험실1 단일 센서 조회 (하위 호환용)
* `GET /api/history?limit=25` : `GAS_WEBAPP_URL`을 통해 구글 시트에 누적된 구역별 최근 기록 조회

---

## 5. Google Apps Script 자동 누적 설정 (`apps_script.gs`)

### 1단계: 스크립트 등록 및 권한 승인
1. 새 구글 스프레드시트를 생성하고 상단 메뉴에서 **`확장 프로그램` > `Apps Script`**를 엽니다.
2. `apps_script.gs` 전체 코드를 붙여넣고, 상단의 `RENDER_API_URL`을 본인의 Render 서비스 주소(`/api/sensors`)로 맞춘 뒤 저장합니다.
3. `collectSensorData` 함수를 1회 수동 실행해 권한을 승인합니다. 실행이 완료되면 **`온습도기록`** 시트가 자동 생성되고 3개 구역 데이터가 기록됩니다.

### 2단계: 24시간 자동 수집 트리거 등록
1. 좌측 메뉴의 **트리거(시계 아이콘)** → **`+ 트리거 추가`**를 클릭합니다.
2. 아래와 같이 설정 후 저장합니다.
   * **실행할 함수:** `collectSensorData`
   * **이벤트 소스:** `시간 기반`
   * **시간 유형 / 간격:** `시간 타이머` / `1시간마다`
   * *(참고: Render 무료 인스턴스 콜드 스타트에 대비해 실패 시 5초 대기 후 1회 자동 재시도 로직이 포함되어 있습니다.)*

### 3단계: 누적 기록 조회용 웹 앱 배포
1. 우측 상단 **`배포` > `새 배포`** → 유형 **`웹 앱`**을 선택합니다.
2. **다음 사용자 권한으로 실행:** `나` / **액세스 권한이 있는 사용자:** **`모든 사용자`**로 설정 후 배포합니다.
3. 발급된 웹 앱 URL(`https://script.google.com/macros/s/.../exec`)을 시크릿 창에서 열어 JSON 응답이 정상 출력되는지 확인한 뒤, Render의 `GAS_WEBAPP_URL` 환경 변수에 등록합니다.

---

## 6. 무료 플랜 운영 기준 (API 한도 최적화)

* **Render 무료 플랜:** 월 750시간 제공 (단일 서비스 상시 가동 기준 월 744시간 내 안정 운영)
* **Tuya 무료 플랜:** 월 약 26,000건 API 호출 제한
  * Apps Script 1시간 주기 자동 수집(3개 센서): **1일 72회 / 월 약 2,160회**
  * 대시보드 기본 갱신 주기를 **1시간**으로 설정하여 무료 한도 내에서 여유롭게 24시간 운영 가능