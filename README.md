# 피네 (FINE)

<p align="center">
  <img src="./frontend/public/logo.png" width="200">
</p>
<p align="center">
  실시간 Vision AI 기반 지능형 재활 운동 코칭 서비스
</p>

---

## 1. 프로젝트 소개

### 프로젝트 개요

피네(FINE)는 수술·부상 후 손 재활이 필요한 고령 환자가 자택에서도 치료사 수준의 코칭을 받을 수 있도록 만든 실시간 Vision AI 재활 운동 코칭 서비스입니다. 고령 1인 가구 증가와 홈 재활 수요 확대에 비해, 기존 홈 재활 서비스는 환자의 당일 컨디션을 반영하지 못하는 일방적 목표 설정으로 이탈률이 높고 무리한 운동으로 통증이 악화되는 문제, 조명·카메라 각도·신체 가림에 취약한 Vision AI 인식 정확도 문제를 안고 있었습니다. 피네는 MediaPipe Hands 21개 랜드마크와 DTW·ROM 이중 채점 알고리즘으로 손 재활 동작을 실시간 분석하고, 의사 승인 기반 LLM 리포트로 환자-의료진을 연결합니다.

### 프로젝트 정보

| 항목      | 내용                        |
| ------- | ------------------------- |
| 프로젝트명   | 피네 (FINE)                 |
| 제작 기간   | 2026.05.27 ~ 2026.07.02 |
| 팀원 수    | 5명 (팀명: 유성우)               |
| 프로젝트 유형 | 팀 프로젝트 (스마트인재개발원 우수상 수상 · 2026.07.09) |
| 담당 역할   | 프론트엔드 전체 구현, API 설계, Docker/Kubernetes 인프라 분리, 음성 챗봇·손 추적(MediaPipe)·DTW 연산 |

---

## 2. 주요 기능

### 2.1 실시간 Vision AI 동작 분석 (DTW + ROM 이중 채점)

브라우저가 `getUserMedia`로 캡처한 프레임을 100ms 주기로 WebSocket을 통해 AI 서버로 전송하면, MediaPipe `HandLandmarker`로 추출한 21개 랜드마크를 기준으로 가이드 동작 대비 DTW(Dynamic Time Warping) 유사도 50% + 관절 각도 기반 ROM 달성도 50%를 가중 합산해 실시간 일치율을 산출합니다. 손바닥 법선 벡터로 손 방향 틀어짐을 감지해 최대 30% 곱셈 페널티도 추가로 반영합니다.

* 관절별 신호등(green/yellow/red) 피드백 및 한국어 음성 안내
* 임상 문헌 기반 서동증(bradykinesia) 감지 휴리스틱으로 적응형 난이도 조절
* 과부하 감지 시 단계적 안전 종료 + 직전 5초 GIF 근거 캡처

### 2.2 처방–리포트 승인 워크플로

의사가 손가락·관절(MCP/PIP/DIP/IP) 단위로 ROM 목표와 운동을 처방하면, 매일 운동 종료 후 LLM이 수집된 수치 데이터로 리포트 초안을 생성하고 의사가 검토·수정해 승인하는 휴먼-인-더-루프 구조입니다.

* SQLAlchemy 16개 엔티티, Alembic 마이그레이션 14건으로 반복 개선한 재활 이력 데이터 모델
* OpenAI 호출 실패 시 수치 데이터 기반 폴백 텍스트를 자동 생성하는 장애 허용 구조
* 승인 시 환자·보호자에게 알림 자동 발송

### 2.3 3중 가드레일을 갖춘 LLM 음성 챗봇

Whisper STT → 욕설 필터 → 의료 조언·탈옥 시도 입력 차단(정규식) → ChromaDB RAG 검색 → GPT-4o-mini 응답 생성 → 출력 재검사(진단·처방 표현 필터링) → TTS 순서로 처리하는 음성 챗봇입니다. 시스템 프롬프트 레벨과 정규식 레벨의 이중 방어로 노인 환자 대상 서비스의 안전성을 확보했습니다.

---

## 3. 화면 구성

### 실시간 Vision AI 코칭 화면

![실시간 Vision AI 코칭 화면](./frontend/public/실행화면-실시간코칭.png)

환자가 운동을 수행하는 동안 손 랜드마크를 실시간으로 오버레이해 보여주고, 정확도(Accuracy)와 세트·횟수 진행률을 함께 표시합니다. DTW·ROM 기반 일치율이 실시간으로 갱신되며, 운동 종료 버튼으로 세션을 마칠 수 있습니다.

### 치료 중 촬영 사진 및 AI 소견

![치료 중 촬영 사진 및 AI 소견](./frontend/public/실행화면-치료사진및소견.png)

운동 중 과부하 감지 시점 등 근거 자료로 캡처된 사진과, 재활 요약·주치의 최종 소견을 함께 보여줍니다. 소견은 LLM이 자동 생성한 초안이며 의료진 확인 후 게시된다는 점을 화면에 명시합니다.

### 일일 운동 리포트 (의사용)

![일일 운동 리포트](./frontend/public/실행화면-일일운동리포트.png)

의사가 환자별 일일 운동 결과를 확인하는 화면입니다. 전체 순응도(Overall Compliance), 평균 정확도(Accuracy Average)와 함께 오므린/편 자세별 달성률, 관절(MCP/IP)별 목표·최소·최대 ROM 수치를 표로 제공합니다.

---

## 4. 기술 스택

### Language

* Python 3.12 (AI 서버 · 백엔드)
* JavaScript / JSX (프론트엔드)

### Frontend

* React 19.2.6
* React Router DOM 7.17.0
* Vite 8.0.12
* Tailwind CSS 3.4.19
* Web Audio API 기반 자체 VAD(Voice Activity Detection) 구현 (별도 상태관리 라이브러리 없이 React 기본 훅으로 구성)

### Backend

* FastAPI, Uvicorn[standard]
* SQLAlchemy, Alembic (PostgreSQL ORM / 마이그레이션)
* python-jose, bcrypt (JWT 발급·검증, 비밀번호 해시)
* httpx (소셜 로그인 API 호출)
* chromadb (RAG 벡터 검색)
* firebase-admin (재활 캡처 이미지 업로드)

### AI / Vision

* MediaPipe 0.10.35 (`HandLandmarker`, 21개 랜드마크)
* OpenCV(-headless) 4.13.0.92
* NumPy 2.4.6 (DTW 거리 행렬 직접 구현)
* Pillow 12.2.0 (GIF 캡처 인코딩)
* OpenAI: `gpt-4o-mini`(리포트·챗봇), `whisper-1`(STT), `tts-1`(TTS), `text-embedding-3-small`(RAG 임베딩)

### Database

* PostgreSQL + SQLAlchemy ORM (엔티티 16개, Alembic 마이그레이션 14건)
* ChromaDB (운동 정보 RAG 벡터 검색)
* Firebase Storage (재활 캡처 GIF)

### Infrastructure

* Docker (서비스별 개별 Dockerfile: ai / backend / frontend)
* Kubernetes (Deployment / Service / Ingress, `k8s/` 매니페스트)
* Nginx (프론트엔드 정적 파일 서빙 + Ingress 라우팅)
* NCP(네이버클라우드플랫폼) 컨테이너 레지스트리

### Development / Collaboration

* GitHub
* Figma (화면 설계)
* Postman (API 테스트)
* DBeaver (DB 관리)

---

## 5. 시스템 아키텍처

![시스템 아키텍처](./frontend/public/시스템아키텍처-FINE.png)

브라우저가 `getUserMedia`로 프레임을 캡처해 100ms마다 AI 서버(WebSocket, 8000번 포트)로 전송합니다. AI 서버는 연결마다 독립된 큐와 추적 스레드를 할당해 다중 사용자를 격리하고, 분석 결과를 1:1로 되돌려줍니다. 세션 종료 시 로그·캡처 데이터는 REST API로 백엔드(8001번 포트)에 전달되어 PostgreSQL에 저장되고, GIF는 Firebase Storage에 업로드됩니다. 백엔드는 매일 운동 데이터를 집계해 `ai/llm_client.py`를 프로세스 내부에서 직접 import해 LLM 리포트를 생성합니다. 인증은 JWT를 REST는 헤더로, WebSocket은 쿼리 파라미터로 전달하며, AI 서버와 백엔드가 동일한 `SECRET_KEY`를 공유해 stateless하게 토큰을 검증합니다.

### 구성 요소

| 구성 요소      | 역할   |
| ---------- | ---- |
| Frontend (React/Vite) | 웹캠 프레임 캡처·전송, 실시간 피드백 UI, 의사/환자 대시보드 |
| AI 서버 (FastAPI + MediaPipe, WS 8000) | 손 랜드마크 추출, DTW·ROM 채점, 과부하 감지, GIF 캡처 |
| Backend (FastAPI REST, 8001) | 인증, 처방/리포트 CRUD, LLM 리포트 생성, 음성 챗봇 |
| PostgreSQL | 환자·처방·운동 로그 등 핵심 데이터 저장 |
| ChromaDB | 운동 정보 RAG 벡터 검색 |
| Firebase Storage | 재활 캡처 GIF 저장 |
| OpenAI API | 리포트 생성, STT/TTS, 챗봇 응답 |

---

## 6. 프로젝트 구조

```text
Project-FINE/
├── ai/                       # Vision AI 분석 서버 (FastAPI, WebSocket 8000)
│   ├── hand_tracking.py      # 동작 판별·DTW·ROM·신호등·과부하·GIF 캡처
│   ├── websocket_server.py   # SessionManager로 접속자별 세션 격리
│   ├── landmark_utils.py
│   ├── feedback_trigger.py
│   ├── llm_client.py / llm_prompts.py
│   └── requirements.txt
├── backend/                  # FastAPI REST API 서버 (8001)
│   ├── app/
│   │   ├── main.py
│   │   ├── routers/          # auth, patients, reports, chat 등
│   │   ├── models/           # SQLAlchemy 모델 16개
│   │   ├── schemas/
│   │   ├── crud/
│   │   ├── services/         # llm_report_generator, firebase_storage
│   │   └── alembic/versions/
│   └── requirements.txt
├── frontend/                 # React + Vite
│   ├── public/                # 로고, 아키텍처 이미지, 가이드 영상
│   └── src/
│       ├── pages/patient/
│       └── pages/doctor/
├── k8s/                       # Kubernetes 매니페스트 (ai/backend/frontend)
└── README.md
```

### 주요 디렉토리

| 디렉토리         | 설명             |
| ------------ | -------------- |
| `ai/`        | 실시간 Vision AI 파이프라인 (MediaPipe, DTW/ROM 채점) |
| `backend/app/routers` | HTTP 요청 처리, 입력 검증 |
| `backend/app/services` | 리포트 생성·Firebase 업로드 등 비즈니스 로직 |
| `backend/app/models` | SQLAlchemy ORM 모델 |
| `k8s/`       | Kubernetes Deployment/Service/Ingress 매니페스트 |

---

## 7. 트러블슈팅

<details>
<summary><b>7.1 다중 사용자 동시 접속 시 세션 데이터 혼선</b> — WebSocket 처리 로직이 프레임·분석 결과를 공유 상태로 다뤄 환자 간 데이터가 뒤섞일 위험</summary>

**Why**
손 추적 파이프라인이 로컬 웹캠 하나를 전제로 한 동기 처리 구조였기 때문에, 다중 커넥션 환경에서 전역 버퍼(DTW 누적 시퀀스, 적응형 baseline 상태 등)를 공유하면 레이스 컨디션으로 이어질 수 있었습니다.

**Solution**
`SessionManager`를 도입해 WebSocket 연결마다 독립된 `frame_queue`/`data_queue`/전용 스레드를 할당하고, 로컬 웹캠 대신 클라이언트가 보낸 프레임을 큐에서 소비하는 `QueueVideoCapture`로 캡처 소스를 추상화했습니다. 전송도 브로드캐스트가 아닌 커넥션별 개인화 전송(`send_personal_data_loop`)으로 분리했습니다.

**Result**
세션 간 자원이 완전히 격리되어 세션 혼선 없이 다중 사용자 동시 접속을 지원하게 되었고, AI 서버 컨테이너가 호스트 웹캠 장치에 의존할 필요가 사라져 Docker/Kubernetes 배포가 단순해졌습니다.

**Takeaway**
전역 상태를 공유하지 않고 연결(세션) 단위로 자원을 완전히 격리하면, 동시성 버그를 사후에 하나씩 방어하기보다 애초에 발생할 수 없는 구조로 만들 수 있다는 것을 배웠습니다.

</details>

<details>
<summary><b>7.2 GIF 캡처로 인한 메인 루프 지연</b> — 원본 프레임 그대로 GIF 인코딩하면 실시간 분석 루프가 멈춘 것처럼 보이는 현상</summary>

**Why**
Pillow GIF 인코딩 비용이 프레임 수에 비례하는데, 시간 기반 슬라이딩 윈도우가 원본 fps 그대로 프레임을 누적해 인코딩 대상 프레임 수가 과도했습니다.

**Solution**
GIF 저장용 프레임을 10fps로 다운샘플링하고 5초 구간만 유지하도록 슬라이딩 윈도우 크기를 제한했습니다. 캡처·인코딩 작업도 메인 트래킹 루프와 비동기로 분리했습니다.

**Result**
구간 길이는 유지하면서 인코딩 부담을 대폭 줄여, 실시간 분석 루프의 체감 프리징 없이 근거 자료 캡처 기능을 유지했습니다.

**Takeaway**
근거 자료 보존처럼 "정확히 재현"할 필요가 없는 부가 기능은 원본 품질을 그대로 쓰기보다 목적에 맞게 다운샘플링하고, 무거운 작업은 메인 로직과 비동기로 분리하는 것이 체감 성능에 큰 영향을 준다는 것을 배웠습니다.

</details>

<details>
<summary><b>7.3 엄지 손가락 관절 구조 오설계로 인한 데이터 정합성 문제</b> — 모든 손가락에 동일한 MCP/PIP/DIP 3관절 체계를 적용해 엄지 데이터가 잘못 저장됨</summary>

**Why**
초기 스키마는 모든 손가락에 동일하게 MCP/PIP/DIP 3관절 체계를 적용했지만, 엄지는 해부학적으로 PIP가 없고 IP 관절 하나만 존재합니다. CheckConstraint가 모든 손가락에 동일한 관절 집합을 강제하고 있어 엄지의 실제 구조(IP)를 표현할 방법이 없었고, 이미 3개 테이블에 엄지 데이터가 PIP로 잘못 저장되어 있었습니다.

**Solution**
Alembic 마이그레이션에서 CHECK 제약에 IP를 추가하는 동시에, 엄지·PIP 조합 레코드를 찾아 중복 여부를 확인한 뒤 IP로 안전하게 이관하는 로직을 작성했습니다. `downgrade()`에도 역방향 이관을 대칭 구현해 롤백 가능성을 확보했습니다.

**Result**
해부학적으로 정확한 관절 모델을 데이터 손실이나 제약 위반 없이 반영했고, 이후 리포트 로직이 엄지 IP 관절을 정확히 집계하도록 개선되었습니다.

**Takeaway**
스키마를 설계할 때 도메인의 예외 케이스(여기서는 손가락별 해부학적 차이)를 처음부터 반영하지 못하면, 나중에는 스키마만 고치는 게 아니라 이미 쌓인 운영 데이터를 안전하게 이관하는 별도의 작업이 반드시 뒤따른다는 것을 배웠습니다.

</details>

<details>
<summary><b>7.4 LLM 챗봇의 안전성 확보</b> — 시스템 프롬프트만으로는 탈옥 시도·복약/처방 관련 위험한 답변 생성 가능성을 배제할 수 없음</summary>

**Why**
LLM은 시스템 프롬프트만으로 모든 우회 시도를 100% 차단한다고 보장할 수 없는 확률적 모델이므로, 프롬프트 레벨 방어만으로는 결정론적 가드가 부족했습니다.

**Solution**
입력 단계 정규식 필터(의료 조언·탈옥 시도 차단) → 시스템 프롬프트 가드레일 → 응답 생성 후 출력 재검사(진단·처방 표현 감지 시 고정 안전 응답으로 대체)의 3중 방어 체계를 구현했습니다.

**Result**
입력→모델 응답→출력 세 지점에서 각각 독립적으로 검증해, 단일 지점 실패에도 전체 시스템 안전성이 무너지지 않는 심층 방어(defense in depth) 구조를 갖췄습니다.

**Takeaway**
LLM은 확률적 모델이라 프롬프트 레벨 방어만으로는 모든 우회를 막을 수 없고, 입력·모델 응답·출력 각 지점에서 독립적으로 검증하는 심층 방어(defense in depth) 구조가 필요하다는 것을 배웠습니다.

</details>

<details>
<summary><b>7.5 AI 분석 시 손 방향(Z축) 오류 미검출</b> — 2D 좌표만으로 동작을 판별해 손이 카메라 축 방향으로 틀어져도 감지하지 못함</summary>

**Why**
관절 각도만으로는 손이 카메라를 정면으로 향하는지, 옆으로 틀어졌는지를 구분할 수 없어 손 방향 오류가 채점에 반영되지 않았습니다.

**Solution**
손목·검지·소지 랜드마크로 손바닥 평면을 정의하고, 이 평면의 법선 벡터가 카메라 축과 이루는 각도로 Z축 회전 여부를 판단하도록 로직을 추가했습니다.

**Result**
손 방향 틀어짐을 최종 일치율에 최대 30% 곱셈 페널티로 반영할 수 있게 되어, 카메라 각도에 따른 오채점을 줄였습니다.

</details>

---

## 8. 테스트

### 테스트 환경

* Python 표준 스크립트 기반 검증 (`ai/test_feedback_trigger.py`, `ai/test_llm_client.py`, `ai/test_notification_trigger.py`)

### 테스트 방법

```bash
cd ai
python test_feedback_trigger.py
python test_llm_client.py
python test_notification_trigger.py
```

### 테스트 결과

신호등 피드백 트리거 로직, LLM 클라이언트 응답 처리, 백엔드 알림 전송 로직을 실제 세션 흐름 없이 mock 데이터로 검증합니다.

---

## 9. 실행 방법

### 요구 사항

* Python 3.12
* Node.js (React 19 / Vite 8 기준)
* PostgreSQL 인스턴스
* 웹캠 (브라우저 `getUserMedia`가 접근하며, AI 서버가 직접 접근하지 않습니다)

> 브라우저 `getUserMedia`는 `localhost` 또는 HTTPS 오리진에서만 동작합니다.

### 설치 및 실행 — AI 서버

```bash
python -m venv venv
venv\Scripts\activate            # Windows
pip install -r ai/requirements.txt
cd ai
python websocket_server.py       # ws://localhost:8000/ws
```

`ai/.env`에 `SECRET_KEY`(백엔드와 동일 값), `OPENAI_API_KEY` 필요.

### 설치 및 실행 — 백엔드

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
cd app
alembic upgrade head
uvicorn main:app --host 0.0.0.0 --port 8001 --reload
```

### 환경 변수 설정

`backend/.env`

```text
DATABASE_URL=
SECRET_KEY=            # AI 서버와 동일한 값
OPENAI_API_KEY=
FRONTEND_URL=
FIREBASE_SERVICE_ACCOUNT_PATH=
FIREBASE_STORAGE_BUCKET=
KAKAO_CLIENT_ID=
KAKAO_CLIENT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
NAVER_CLIENT_ID=
NAVER_CLIENT_SECRET=
```

### 설치 및 실행 — 프론트엔드

```bash
cd frontend
npm install
npm run dev               # http://localhost:5173
```

기본값은 백엔드 `http://localhost:8001`, AI 서버 `ws://localhost:8000/ws`를 바라봅니다. 변경하려면 `frontend/.env`에 `VITE_API_URL`, `VITE_WS_URL`을 설정합니다.

---

## 10. 배포

### 배포 환경

* Kubernetes (Deployment / Service / Ingress, nginx-ingress)
* Docker (서비스별 개별 컨테이너: ai / backend / frontend)
* NCP(네이버클라우드플랫폼) 컨테이너 레지스트리

### 배포 구조

세 서비스가 독립 컨테이너로 분리되어 `fine-app` 네임스페이스에 배포됩니다. nginx Ingress가 `/api`는 backend, `/ai`는 AI 서버(WebSocket, 프록시 타임아웃 3600초로 장시간 연결 지원), 나머지는 frontend로 라우팅합니다.

| 서비스 | 내부 포트 | 비고 |
| --- | --- | --- |
| ai | 8000 | 웹캠 마운트 불필요 (브라우저 프레임 수신 모드) |
| backend | 8000 | `PROJECT_ROOT` 환경변수로 AI 모듈 경로 참조 |
| frontend | 80 | `npm run build` 결과를 nginx로 서빙 |

---

## 11. 관련 문서

기획 문서, 발표 자료, API 명세서: [Google Drive](https://drive.google.com/drive/folders/1HSxLMntX8Jye-Pig1oQ4uZaF4K_Hh0Jt?usp=drive_link)

---

## 12. 회고 및 성과

### 담당 업무

* 반응형 페이지 전체 구현 (React·Vite·Tailwind), WebSocket 기반 실시간 운동 데이터 반영, Canvas 오버레이 렌더링
* 프론트엔드 연동 API 설계, Docker 컨테이너 분리, Kubernetes 인프라 적용
* 손 랜드마크 추적(MediaPipe) 및 DTW 연산 알고리즘 설계, 음성 챗봇 설계

### 주요 성과

* MediaPipe 21개 손 랜드마크를 100ms 주기로 실시간 스트리밍 처리하는 파이프라인 구현
* DTW 유사도를 10프레임마다 재계산하도록 설계해 매 프레임 연산 대비 부하 1/10로 절감
* 일일 리포트 100%를 의사가 검토·승인하는 휴먼-인-더-루프 구조로 신뢰성 확보

### 기술적으로 해결한 문제

* 위 트러블슈팅 7.1~7.5 참고

### 프로젝트를 통해 배운 점

다중 사용자 환경에서는 전역 상태를 공유하지 않고 연결(세션) 단위로 자원을 완전히 격리해야 동시성 버그를 사후 방어가 아니라 애초에 발생할 수 없는 구조로 만들 수 있다는 것을 `SessionManager` 도입 과정에서 체감했습니다. 근거 자료 캡처처럼 "정확한 재현"이 필요 없는 부가 기능은 원본 품질을 그대로 쓰기보다 목적에 맞게 다운샘플링하고 메인 로직과 비동기로 분리하는 것이 체감 성능에 크게 영향을 준다는 것도 GIF 캡처 지연 문제를 고치며 확인했습니다. 스키마 설계 단계에서 도메인의 예외 케이스(엄지의 해부학적 관절 구조 차이)를 놓치면, 나중에는 스키마만 고치는 것이 아니라 이미 쌓인 운영 데이터를 안전하게 이관하는 별도 작업이 반드시 따라붙는다는 것도 배웠습니다. LLM은 확률적 모델이라 프롬프트 레벨 방어만으로는 모든 우회를 막을 수 없고, 입력·모델 응답·출력 각 지점에서 독립적으로 검증하는 심층 방어(defense in depth) 구조가 필요하다는 것을 챗봇 가드레일을 설계하며 확인했습니다. 관절 각도 같은 2D 정보만으로는 손이 카메라 축 방향으로 틀어졌는지 구분할 수 없어, 도메인에 맞는 별도 지표(손바닥 법선 벡터)를 추가해야만 놓치는 오류 유형이 있다는 것도 배웠습니다.

### 개선할 점

과부하(운동 차단) 이벤트를 백엔드에 알리는 `send_notification_to_backend()`가 호출하는 `/api/doctor-notifications`가 실제 백엔드 라우터 경로(`/doctor/me/notifications`, GET·PATCH만 지원)와 달라 AI가 감지한 과부하가 의사 알림으로 이어지지 않습니다 — 엔드포인트를 맞추거나 라우터를 추가해야 합니다. 같은 이유로 `send_report_to_backend()`(POST `/api/llm-reports`)도 대상이 없어 테스트 코드에서만 호출되는 죽은 경로로 남아 있습니다. `patient_rom_setting`·`prescription_finger_setting`·`finger_accuracy`의 `joint_type` CHECK 제약이 `finger_type`을 참조하지 않아 "엄지는 MCP/IP만, 나머지는 MCP/PIP/DIP만"이라는 규칙이 DB·API 어디에도 강제돼 있지 않습니다 — 마이그레이션 한 번으로 과거 데이터만 옮겨놓은 상태라 제약 보강이 필요합니다. WebSocket 연결 시 `doctor_id`를 클라이언트가 보낸 값 그대로 신뢰하고 서버가 실제 담당의인지 검증하지 않는 권한 검증 공백도 있습니다. `frontend/docker-compose.yml`의 `VITE_API_URL`/`VITE_WS_URL`이 배포 도메인으로 하드코딩돼 있어 로컬에서 Docker로 프론트엔드를 빌드하면 로컬 백엔드와 연결되지 않는 문제도 남아 있습니다. 프롬프트 인젝션 방어는 욕설 필터 하나뿐이라, 별도의 인젝션 탐지 로직 보강도 필요합니다.

---

## 13. 알려진 제한사항

AI 서버의 `notification_trigger.send_notification_to_backend()`는 운동 차단(과부하) 발생 시 백엔드의 `/api/doctor-notifications`로 POST를 시도하지만, 백엔드에는 이 경로가 없습니다. `doctor_notifications.py`의 실제 prefix는 `/doctor/me/notifications`이고 거기에는 GET·PATCH만 있어 POST를 받지 않습니다. 즉 AI가 감지한 과부하 이벤트는 현재 백엔드 DB나 의사 알림으로 이어지지 않습니다.

같은 이유로 `ai/llm_client.py`의 `send_report_to_backend()`(POST `/api/llm-reports`)도 대상 엔드포인트가 없습니다(실제 경로는 `/reports/llm`). 이 함수와 `generate_prescription_adjustment()`는 `ai/test_llm_client.py`에서만 호출되고, 운영 코드에서는 사용되지 않습니다. 실제로 동작하는 LLM 호출은 일일 리포트 생성(`generate_daily_report_content`)뿐이며, 백엔드가 `ai/llm_client.py`를 직접 import해서 같은 프로세스 안에서 호출하는 구조입니다(REST 호출이 아닙니다). OpenAI 호출이 실패하면 `_fallback_report_text()`가 만든 정형 텍스트로 대체됩니다.

`patient_rom_setting`, `prescription_finger_setting`, `finger_accuracy`의 `joint_type` CHECK 제약은 `IN ('MCP', 'PIP', 'DIP', 'IP')` 값 목록만 검사하고 `finger_type`을 참조하지 않습니다. "엄지는 MCP/IP만, 나머지 손가락은 MCP/PIP/DIP만 허용"이라는 규칙은 DB와 API 어디에도 강제되어 있지 않으며, 마이그레이션 `h3c4d5e6f7g8`가 과거 데이터를 한 번 이전해 준 것일 뿐입니다.

WebSocket 연결 시 `patient_id`는 JWT에서 추출하지만, `doctor_id`는 클라이언트가 `start` 메시지에 넣어 보낸 값을 그대로 신뢰합니다. 서버 측에서 그 의사가 실제로 해당 환자의 담당의인지 검증하지 않습니다.

`ai/hand_tracking.py`가 생성한 GIF 캡처는 `ExerciseSession.jsx`의 `uploadCaptureGifs()`가 받아 `POST /patients/me/exercise-sessions/{rehab_session_id}/captures`로 백엔드에 업로드하고, 백엔드는 Firebase Storage에 올린 뒤 URL을 `rehab_exercise_capture`에 저장합니다. 의사 화면(`DailyReport.jsx`)은 이 데이터를 `capture_gifs`로 조회합니다. GIF는 `session_end` 이후 약 2~2.5초 뒤 AI 서버에서 전송되므로, 프론트엔드는 이전 WebSocket을 3.5초 더 열어두고 GIF를 수신한 뒤 닫는 방식으로 연속 운동 시 GIF 유실을 방지합니다.

`frontend/docker-compose.yml`의 `VITE_API_URL`/`VITE_WS_URL`이 배포 도메인으로 하드코딩되어 있습니다. 이 파일을 그대로 써서 `docker-compose up`으로 프론트엔드를 빌드하면 API 요청이 모두 배포 서버로 날아가고 로컬 백엔드와 연결되지 않습니다. 로컬에서 Docker로 프론트엔드를 빌드하려면 해당 값을 `http://localhost:8001`/`ws://localhost:8000/ws`로 변경해야 합니다.

`patient_notification.notification_type` CHECK 제약은 `'처방등록'`, `'운동미수행'` 두 값을 허용하고 `nudge_step` 컬럼도 추가되어 있지만, 실제로 `notification_type="운동미수행"`인 알림을 생성하는 코드는 라우터·crud·services 어디에도 없습니다. 즉 운동을 안 한 환자에게 단계적으로 알림을 보내는 기능은 DB 스키마만 준비되어 있고 동작하는 코드는 아직 없습니다.

---

## 14. 한계 및 면책 고지

이 섹션은 ISO/IEC TS 42119(AI 시험·검증)와 ISO 42001(AI 관리체계)의 권고 기준을 참고해 작성했습니다.

### 의료적 한계

피네는 의사의 처방을 기반으로 동작하는 재활 보조 도구로, 의학적 진단이나 치료를 대체하지 않습니다. 시스템이 제공하는 운동 일치율, 신호등 피드백, 세션 종료 판정은 사용자의 동작을 안내하는 보조 정보이며, 임상적 판단의 근거로 사용해서는 안 됩니다. 사전 문진에서 이상이 감지된 환자에게 제공되는 주변 병원 검색 기능은 편의를 위한 정보 제공이며, 의학적 처치나 진단 행위가 아닙니다.

### AI 알고리즘 한계

일치율 산출에 사용되는 DTW:ROM 5:5 가중합 구조와 손 방향 페널티 계수는 연구 목적의 휴리스틱이며, 임상적 유효성이 검증된 알고리즘이 아닙니다. 코드 내부에도 "재활 피드백용 heuristic이며 UPDRS 점수를 재현하는 검증된 알고리즘이 아니다"라고 명시되어 있습니다. 적응형 난이도 자동 완화는 운동 지속성을 돕기 위한 기능이며, 의사가 처방한 목표값 자체를 변경하지 않습니다.

### 보안 및 개인정보 한계

현재 구현된 보안 조치는 다음과 같습니다. 비밀번호는 bcrypt로 해시해 저장하며 평문은 저장하지 않습니다. API 접근은 JWT로 인증하고, 의사/환자 역할을 모든 엔드포인트에서 구분합니다. 소셜 로그인은 OAuth 2.0 흐름을 따릅니다.

현재 구현되지 않은 보안 조치도 있습니다. DB 레벨 컬럼 암호화가 적용되어 있지 않습니다. PostgreSQL 연결에 SSL/TLS가 구성되어 있지 않습니다. DB 자동 백업 및 접근 이력(Audit Log) 기능이 없습니다. 프로덕션 배포 시에는 이 항목들을 별도로 적용해야 합니다.

### 엣지 케이스 처리

실제 코드에서 처리하는 케이스와 그렇지 않은 케이스를 구분합니다.

**처리됨:**
- 손 미감지가 연속 30프레임 이상 지속되면 유사도 버퍼와 카운트를 초기화해 이전 데이터가 누적되지 않게 합니다.
- 브라우저 카메라 프레임 큐(`QueueVideoCapture`)에서 프레임을 가져오지 못하면 루프가 안전하게 종료됩니다.
- 카메라가 다른 프로그램에서 점유 중일 때(`NotReadableError`) 프론트엔드가 구체적인 안내 메시지("AI 서버/카메라 앱/다른 브라우저 탭을 종료한 뒤 다시 시도하세요")를 표시합니다.
- MediaPipe 검출/추적 신뢰도 0.7 미만의 결과는 유효한 손으로 인정하지 않아, 조명이 불량하거나 손이 부분적으로 가려진 경우 해당 프레임의 카운팅과 DTW 계산이 건너뜁니다.
- 환자가 종료 버튼을 누르면 WebSocket으로 `{"action":"stop"}`이 전송되고 `stop_event.set()`으로 추적 스레드가 안전하게 종료됩니다.
- 여러 환자가 동시에 AI 서버에 접속해도 각 WebSocket에 독립적인 frame_queue·data_queue·추적 스레드가 할당되어(`SessionManager`), A 환자의 분석 결과가 B 환자에게 전달되는 세션 혼용이 발생하지 않습니다.

**미처리:**
- 세션 도중 반대 손으로 전환하는 기능이 없습니다. 손 방향(`hand="left"/"right"`)은 세션 시작 시 고정되며 중간에 변경되지 않습니다.
- 극단적인 저조도나 역광 환경에서 MediaPipe가 손을 아예 감지하지 못할 경우, 별도 오류 메시지 없이 손 미감지 상태로 처리됩니다(세션이 자동으로 종료되지 않습니다).

### LLM 프롬프트 보안

현재 프롬프트 인젝션 방어 로직은 별도로 구현되어 있지 않습니다. 다만 두 가지 가드가 존재합니다. 첫째, `utils/profanity.py`의 욕설 필터가 STT 변환 텍스트에 적용되며, 감지 시 고정된 안내 문구를 반환하고 LLM을 호출하지 않습니다. 둘째, 챗봇 시스템 프롬프트가 "손 재활 관련 질문에 2~3문장으로 답하라"는 역할 지침을 포함하지만, 이는 언어 모델의 best-effort 설정이며 모든 비관련 입력을 차단하는 기술적 보장은 아닙니다.
