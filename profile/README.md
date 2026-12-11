# SKan · HR 증빙 검수 AI 서비스

> 이 문서는 프로젝트 전체와 제출 코드의 실행을 안내합니다. 아래 `backend/`, `frontend/` 등의 경로와 `run-local.sh`는 제출 코드 ZIP의 최상위 폴더를 기준으로 합니다. 이 조직 프로필 저장소에는 실행 코드가 없으며, 각 구성요소는 아래 개별 저장소에서 관리합니다. 일부 저장소는 팀 접근 권한이 필요합니다. `FREEZE_MANIFEST.json` 등의 제출 기록은 제출 패키지에 포함된 경우 해당 파일을 참고합니다.

| 저장소 | 링크 |
|---|---|
| Frontend | [frontend](https://github.com/FinalProjP05-6/frontend) |
| Backend | [backend](https://github.com/FinalProjP05-6/backend) |
| Document AI | [document-ai](https://github.com/FinalProjP05-6/document-ai) |
| Decision AI | [decision-ai](https://github.com/FinalProjP05-6/decision-ai) |
| RAG | [rag](https://github.com/FinalProjP05-6/rag) |
| 배포 | [deploy](https://github.com/FinalProjP05-6/deploy) |


- 팀명: **오합지존 (판교캠퍼스 5반 6팀)**
- 프로젝트명: **SKan : HR 서류 검수를 자동화 하는 AI 서비스 (학자금/의료비 지원을 위한 증빙 검수 Agent(결정 모델(Jev) 기반))**
- 코드 기준: 2026-12-11 GitHub main 스냅샷. 저장소별 정확한 커밋은 아래 표와 `FREEZE_MANIFEST.json`을 따른다.
- 서비스 주소: https://p5-6.skala-ai.com (캠퍼스 네트워크·별도 접속 인증이 필요할 수 있음). 접속 인증값은 제출하지 않는다.

## 팀원 및 역할

| 팀원 | 역할 | 담당 |
|---|---|---|
| 김태관 | PM·AI | OCR, 문서 구조화 및 정보 추출 연계 |
| 박영신 | AI·BE | Jev 판단 기준, 공통 데이터 형식, 규정 검사 연계 |
| 장하은 | FE·RAG | 규정 구조화, 근거 검색, 화면 개발 |
| 최세민 | AI·화면 기획 | OCR 고도화, 추출 결과 표준화, 와이어프레임 |
| 함형민 | BE·DevOps | 신청과 검수 API, 데이터베이스, 워커와 인프라 연동 |


판교캠퍼스 5반 6조 오합지존. 직원이 올린 증빙(학자금 납입증명서, 진료비 영수증, 자동차등록증)을 OCR로 읽고, 규정 YAML로 검사하고, 규칙으로 정하지 못한 항목만 Jev(외부 AI)에 물어서 HR 담당자가 승인·반려·보완을 결정할 근거를 정리하는 서비스입니다. 자동 승인은 하지 않고 최종 결정은 HR이 합니다.

- 배포 주소: https://p5-6.skala-ai.com (캠퍼스 네트워크·Basic Auth 필요. 인증정보는 팀에 별도 문의)

- 시연 사용자: 사원 `1001`·`1002`, HR `9001` (로그인 화면에서 고릅니다. 시연용 역할 선택이며 정식 인증이 아닙니다)

## 폴더 구성

| 폴더 | 역할 | 기술 |
|---|---|---|
| `backend/` | 업무 API(FastAPI)와 워커 2종. 신청·파일·작업 큐·판독 결과·규정 검사(Rule Engine)·HR 결정·이력 | Python 3.11, FastAPI, SQLAlchemy 2, Alembic, PostgreSQL |
| `frontend/` | 직원 신청·현황 화면, HR 검수함·상세·대시보드·이력, 규정 관리자 전용 화면 | Vue 3, Vite, nginx |
| `document-ai/` | 문서 판독 라이브러리. OCR, 필드·항목 추출, 원문 근거 연결, 0원·미기재·판독 불가 구분 | Python, PaddleOCR |
| `decision-ai/` | Jev 판단 라이브러리. 규칙으로 정하지 못한 조건의 질문·선택지 구성, 응답 구조화, 외부 전송 경계 | Python, Typesafe Jev SDK |
| `rag/` | 규정 조항·판정 사례 검색과 학교 명부. 학교 명부는 backend가 스냅샷으로 가져가 씁니다 | Python |
| `deploy/` | EKS 배포 설정(Kustomize)과 수동 반영 스크립트 | Kubernetes, Kustomize |

`document-ai`, `decision-ai`는 HTTP 서버가 없는 라이브러리이고 backend 워커가 import해서 호출합니다.

## 구성과 처리 흐름

```
Frontend(Vue) ─/api─▶ api(FastAPI) ──▶ PostgreSQL(신청·문서·작업 큐·판독·검수·결정)  /  S3(원본 파일)
                                          ▲
                 ┌────────────────────────┴────────────────────────┐
           extract-worker (jobs kind=extract)              review-worker (jobs kind=review)
           └─ document-ai: OCR·필드 추출·근거             └─ Rule Engine(규정 YAML) → 미결 조건만 decision-ai → Jev
```

1. 직원이 신청하고 파일을 올리면 api가 신청·문서를 저장하고 같은 트랜잭션에서 판독 작업을 jobs 테이블에 등록합니다(`backend/app/api/documents.py`).
2. extract-worker가 작업을 가져가 document-ai로 판독하고 결과를 저장한 뒤 검수 작업을 등록합니다(`backend/app/worker/extract.py`).
3. review-worker가 지원 종류(program_code)에 맞는 규정을 실행합니다. 규칙으로 정해지면 끝내고, 정하지 못한 조건 중 외부 전송이 허용된 것만 Jev에 묻습니다(`backend/app/worker/review.py`, `decision_flow.py`).
4. HR이 원본·판독값·규정 결과를 대조해 결정합니다. 판독값을 고치면 규정 검사와 Jev 판단을 다시 합니다(`backend/app/api/claims.py`).

작업 큐는 메시지 브로커 없이 PostgreSQL 테이블(`FOR UPDATE SKIP LOCKED` + lease)로 만들었습니다. 근거와 측정값은 `backend/docs/load-test.md`에 있습니다.

## 요구사항과 코드·테스트 위치

요구사항 ID는 별도 제출한 `1. 프로젝트정의요구사항서`, 테스트 ID와 실행 결과는 `3. 설계서`의 추적표 및 `4. 테스트결함조치결과서`를 따릅니다. 아래 표는 코드 탐색 안내이며, 모든 항목의 신규 실행·Pass를 선언하는 표가 아닙니다.

| 요구사항 | 주요 코드 | 테스트 |
|---|---|---|
| FR-01 신청·증빙 제출·본인 조회·보완 재제출 | `backend/app/api/claims.py`, `backend/app/api/documents.py`, `backend/app/application.py`, `backend/app/upload_rules.py`, `frontend/src/employee/` | `backend/tests/test_claim_application.py`, `test_upload.py` (TC-01) |
| FR-02 문서 판독·원문 근거·값 상태 구분 | `document-ai/document_ai/` (`pipeline.py`, `review.py`, `scenarios/`), `backend/app/worker/extract.py`, `extract_document_ai.py` | `document-ai/tests/test_extraction.py`, `test_review.py` (TC-02) |
| FR-03 규정 검사·AI 보조 판단·HR 결정 | `backend/app/rule_engine/`, `backend/policies/examples/`, `backend/app/worker/review.py`, `decision_flow.py`, `tuition_jev.py`, `decision-ai/decision_ai/` | `backend/tests/test_review_worker_rule_conditions.py`, `test_hr_decisions.py` (TC-03) |
| FR-04 학자금·의료비·자동차등록증 공통 흐름 | `backend/app/worker/scenarios.py`, `vehicle_context.py`, `medical_context.py`, 규정 `vehicle_registration_v1_*.yaml`, `medical_receipt_v1_*.yaml`, `frontend/src/hr/pages/HrCar.vue`, `HrMedical.vue` | `backend/tests/test_vehicle_*.py`, `test_medical_*.py` (TC-04) |
| FR-05 원본 대조·승인·반려·보완·값 수정 재검사 | `backend/app/api/claims.py`(decisions, corrections), `backend/app/corrections.py`, `frontend/src/hr/components/` | `backend/tests/test_hr_decisions.py`, `test_reading_corrections.py` (TC-07) |
| FR-06 대시보드·검수 이력 | `frontend/src/hr/pages/HrDashboard.vue`, `HrHistory.vue`, `backend/app/api/schedule.py`, `hr_calendar.py`, review-history API | `backend/tests/test_schedule.py`, `test_calendar.py`, `frontend/tests/` (TC-08) |
| FR-07 규정 조회·검증·게시·버전 | `backend/app/api/policies.py`, `backend/app/policy_store.py`, `frontend/src/policy/pages/`, `frontend/src/common/api/client.js` | `backend/tests/test_policy_edit.py` (TC-09) |
| NFR-01 접근 제한·개인정보·외부 전송 | `backend/app/api/demo_actor.py`, `backend/app/worker/upload_context.py`, `automatic_context.py`, `decision-ai/decision_ai/outbound.py`, `transmission.py`, `deploy/apps/backend/review-worker.yaml`(Jev 키는 이 워커의 Secret만) | `backend/tests/test_demo_roles.py`, `test_api_logging.py` (TC-05) |
| NFR-02 제출본·규정 버전·이력 보존, 중복 실행 방지 | `backend/app/jobs/`, `backend/app/worker/loop.py`, `backend/migrations/`, `backend/app/models.py` | `backend/tests/test_worker.py`, `test_pg_queue.py`, `test_queue_contract.py` (TC-06) |

## 실행 방법

### A. 배포본

`https://p5-6.skala-ai.com`에서 확인합니다(캠퍼스 네트워크, Basic Auth). 배포 절차는 `deploy/README.md`에 있습니다.

이 ZIP의 deploy 매니페스트에는 FE `f370942`, BE API·extract-worker·review-worker `302b930` 이미지가 기록되어 있어 포함 앱 소스와 일치합니다. **매니페스트 일치와 실제 Pod 배포 완료는 구분합니다.** 이번 ZIP 점검에서는 클러스터 실행 이미지와 새 신청 종단을 확인하지 않았습니다.

### B. 제출 소스만으로 로컬 실행 (AI 저장소 Git clone 불필요)

준비: Python 3.11, [uv](https://docs.astral.sh/uv/), Node.js 22.12 이상인 22 LTS 권장, Docker(DB용) 또는 PostgreSQL 16 이상

```bash
./run-local.sh              # api :8000, 워커 2종, 화면 :5173
REAL_OCR=1 ./run-local.sh   # 실제 OCR까지 (의존성·모델 다운로드, x86_64 권장)
```

- 기본 모드는 OCR과 Jev를 목업으로 바꿔 키 없이 돌아갑니다. 목업 판독은 학자금 예시만 돌려주므로 학자금 흐름(신청 → 판독 → 규정 검사 → HR 결정)을 확인할 수 있습니다. 의료비·자동차등록증 판독은 `REAL_OCR=1`에서 됩니다.
- 화면: `http://127.0.0.1:5173`, API 문서: `http://127.0.0.1:8000/docs`. 로그는 `.local-logs/`에 쌓입니다.
- 스크립트가 하는 일: DB 준비 → backend 의존성 설치(document-ai·decision-ai는 이 ZIP 폴더에서 설치) → 규정 YAML 컴파일 → DB 마이그레이션 → api·워커 실행 → 화면 실행.
- 최초 설치에는 패키지·컨테이너·OCR 모델 다운로드를 위한 인터넷이 필요합니다. 오프라인 실행 패키지는 아닙니다. 외부 유료 AI 키는 기본 실행에 필요 없습니다.
- `run-local.sh`는 실제 Jev 대신 `DECISION_CLIENT=mock`을 지정합니다. `REAL_OCR=1`이어도 실제 Jev 호출 시험이 되는 것은 아닙니다.
- 종료는 `Ctrl+C`입니다. 스크립트가 띄운 프로세스에 종료 신호를 보내지만 Docker DB는 계속 남을 수 있습니다. DB 중지는 `backend/`에서 `docker compose stop db`를 사용합니다. 볼륨을 지우는 `down -v`는 데이터 초기화가 필요할 때만 사용합니다.
- 5173·8000 포트와 기본 DB 포트 15432가 비어 있어야 합니다. Vite는 포트 점유 시 다른 포트로 바뀔 수 있으므로 실제 접속 주소는 `.local-logs/frontend.log`로 확인합니다.
- 스크립트는 ZIP 점검에서 Bash 문법과 실행 권한만 확인했습니다. 압축 해제 환경에서의 전체 기동·종단 시험을 새로 통과했다고 기록하지 않습니다.

### C. Docker Compose (팀 개발 환경과 동일)

`backend/compose.yaml`은 워커 이미지를 만들 때 `document-ai`, `decision-ai`의 Git 저장소에서 고정 커밋을 가져옵니다. 그래서 이 방식은 두 저장소를 `git clone`한 폴더가 backend 옆에 있어야 합니다(zip의 폴더는 Git 기록이 없어 쓸 수 없습니다). 자세한 내용은 `backend/README.md`, `backend/docs/real-ocr.md`에 있습니다.

### 테스트

각 명령은 ZIP의 `SKan_code/` 폴더에서 시작하는 예입니다. `run-local.sh`의 기본 설치가 끝난 환경을 기준으로 합니다. 테스트 DB는 운영 DB와 분리합니다.

```bash
# Backend: 로컬 PostgreSQL 필요. 테스트는 지정 DB 이름에 _test를 붙여 사용합니다.
(cd backend && DATABASE_URL=postgresql+psycopg://app:app@localhost:15432/app .venv/bin/python -m pytest)
# Frontend
(cd frontend && npm ci && npm test && npm run build)
```

Document AI·Decision AI 독립 시험은 각 폴더에 Python 3.11 가상환경을 만든 뒤 실행합니다.

```bash
# Document AI 폴더에서
python -m pip install -e '.[preprocess]' pytest
python -m pytest --ignore=tests/test_local_fee_workbench.py
# Decision AI 폴더의 별도 가상환경에서
python -m pip install -e . pytest
python -m pytest
```

`test_local_fee_workbench.py`는 Git 작업 트리가 필요한 로컬 개발 도구 시험이라 일반 ZIP 시험에서 제외합니다. OCR·외부 모델·추가 도구가 필요한 시험의 설치 조건은 각 저장소 문서를 따릅니다. 위 명령은 실행 안내이며, 이 통합 README 작성 중 전체 테스트를 재실행한 결과가 아닙니다.

## 설정과 비밀값

- 실제 API 키·배포 인증정보를 포함하는 `.env`는 제출하지 않습니다. `.env.example`에는 빈 값 또는 로컬 시험 전용 기본값이 있습니다. 예제 DB 계정은 운영 인증정보가 아닙니다.
- Jev 키(`TYPESAFE_API_KEY`)는 review-worker에만 제공합니다. Compose는 `backend/.env.review-worker`를 해당 서비스에만 주입하고, 클러스터는 review-worker만 참조하는 Secret을 사용합니다. **run-local.sh는 이 파일을 자동으로 읽지 않으며 Decision을 mock으로 고정합니다.** 실제 Jev 시험은 `backend/docs/review-worker.md`에 따라 별도 워커 실행과 키 주입을 구성합니다.
- 키가 없으면 `DECISION_CLIENT=mock`(기본값)으로 동작합니다.

## 외부 유료 AI API

| 서비스 | 쓰는 곳 | 안내 |
|---|---|---|
| Jev (Typesafe AI) | review-worker → `decision-ai`. 규칙으로 정하지 못한 조건만, 개인정보 줄을 뺀 발췌로 호출 | 사이트 [docs.typesafe.ai](https://docs.typesafe.ai), Python SDK [typesafe-ai/typesafe-sdk-python](https://github.com/typesafe-ai/typesafe-sdk-python). 환경변수 `TYPESAFE_API_KEY`, `TYPESAFE_DEFAULT_MODEL`(기본 `jev-1.14.0`). 계정별 계약·크레딧·과금 조건을 따르며 실제 키는 별도 발급·주입 |
| OpenAI (선택, 실험용) | `document-ai`의 의미 매핑 실험 CLI(`python -m document_ai ...`)에서만. 서비스 처리 경로에서는 쓰지 않음 | [platform.openai.com](https://platform.openai.com). 환경변수 `OPENAI_API_KEY` |


### 외부 호출 여부를 확인하는 방법

OCR은 로컬 PaddleOCR이며 외부 유료 모델 호출이 아닙니다. 실제 Jev 호출은 키·클라이언트 설정 외에도 정책 조건, 원문/이미지 전송 허용 범위, 입력의 유효성에 따라 달라집니다. 키가 있어도 호출 0건이 정상일 수 있습니다. 호출 여부는 저장된 `decision_responses`의 `model_result`와 워커 실행 기록을 확인합니다.

제출 deploy 매니페스트는 `REVIEW_AUTO_MASKED_TEXT=true`입니다. 자동 발췌 전송을 끈 경로에서는 별도 승인 문맥이 필요할 수 있습니다. 실제 문서 전체를 모델로 보내거나 개인정보 제거가 완전하다고 보장하는 기능으로 해석하지 않습니다.

## 데이터와 배치

정기적으로 도는 일배치는 없습니다. 서비스가 읽는 고정 데이터와 그것을 만드는 프로그램은 다음과 같고, 모두 작은 파일로 이 zip에 들어 있습니다.

| 데이터 | 위치 | 만드는 방법 |
|---|---|---|
| 규정(학자금 v3, 자동차등록증 v1, 의료비 v1) | `backend/policies/examples/*_authoring.yaml`, `*_bindings.yaml` | `python -m app.rule_engine.policy_review <authoring> --bindings <bindings> --runtime-output <json> --require-executable`로 실행용 JSON 컴파일(이미지 빌드와 `run-local.sh`가 수행). Backend 게시 API로 등록·활성화한 버전은 DB에서 읽습니다. 최신 FE의 새 규정 편집 화면은 아래 설명처럼 목업 전용입니다 |
| 학교 명부(516건)와 학교 종류 기준 | `rag/data/school_registry.csv` → `backend/app/worker/school_registry_snapshot/` | `backend/scripts/sync_school_registry.py`가 rag 고정 커밋에서 복사하고 `manifest.json`에 해시를 남깁니다(수동 실행, 네트워크 없음) |
| 시연용 인사 정보(직원·가족·지급 이력) | `backend/migrations/versions/0017_hr_demo_seed.py`, `backend/app/worker/review_fixtures/hr_profiles_demo.json` | Alembic 마이그레이션이 넣습니다. 모두 가상 값입니다 |
| 규정 조항·판정 사례(RAG) | `rag/data/` | `rag/README.md`의 색인 생성 절차 |
| 부하 시험 | `backend/loadtest/` | `backend/loadtest/README.md` |

운영 업로드 폴더·DB 덤프·개인 로컬 증빙·대용량 OCR 모델은 제출 대상에서 제외합니다. 포함된 fixture와 평가 자료의 용도·출처는 각 저장소 문서를 따릅니다. 이번 점검에서 모든 이미지와 JSON의 개인정보를 전수 육안 검수한 것은 아닙니다.

## 알려진 한계

- 로그인은 시연용 역할 선택과 배포 환경의 Basic Auth뿐이며 정식 SSO/RBAC는 미수용입니다.
- 자동차등록증 소유자 이름 대조와 같은 이름 비교는 사람이 검토한 발췌일 때만 Jev로 보내도록 막아 두었습니다. 업로드 자동 경로에서는 HR 확인으로 넘어갑니다.
- 의료비 비급여 적격(M4)·중복 증빙(M6), ERP·급여 연동은 일정 리스크로 미수용입니다(요구사항 정의서).


## 화면·판단 범위에서 구분할 내용

| 항목 | 구현 및 한계 |
|---|---|
| 규정 관리자 화면 | `/policies`와 `/policies/:program`은 `policy_admin` 전용입니다. 조항 편집·가상 업로드·메모·시뮬레이션은 FE 목업에서만 동작하며 실제 모드는 연동 준비 중을 표시합니다. Backend의 규정 조회·검증·게시·되돌리기 API 구현과 이 화면의 연동 완료는 별개입니다. |
| 금액 | 문서 전체 납부액에는 기숙사비 등 다른 비용이 포함될 수 있습니다. 문서 전체 납부액·지급 후보·확정 지원액·HR 승인액을 구분하며, 원문 금액을 그대로 승인 금액으로 자동 선택하지 않습니다. |
| 지급 | HR 승인은 실제 급여 지급 완료를 뜻하지 않습니다. 자동차등록은 금액 없는 인정형 업무입니다. |
| 판독 | 지원 양식과 확인한 평가 범위가 있습니다. 모든 문서 양식의 정확한 판독이나 진위 확정을 보장하지 않습니다. 미확보·충돌·모호한 항목은 HR 확인 대상으로 남깁니다. |
| 규정·정책 | 학자금·의료비·차량 규정의 프로젝트 설계·팀 가정·현업 확정 여부를 구분하며, 실제 사규 승인본으로 일반화하지 않습니다. |
| 데이터 갱신 | 코드·이미지 버전을 올려도 저장된 판독·검수 결과가 자동으로 최신 결과로 바뀌지 않습니다. |

## 포함 커밋

```
backend      302b930 (2026-12-11)
frontend     f370942 (2026-12-11)
document-ai  0b2daa0 (2026-12-10)
decision-ai  3f9def1 (2026-12-10)
rag          3593d53 (2026-12-03)
deploy       ae74f20 (2026-12-11)
```


## 제출물과 검증 기록

교수님 제출 기준에 따라 요구사항 정의서 → 아키텍처/설계서 → 테스트 결과서 → 구현 코드의 연결을 확인할 수 있도록 구성했습니다. 공식 수용/미수용 범위, 요구사항 ID, 테스트 Pass/Fail·조치·재시험 결과는 지정 템플릿 산출물을 기준으로 합니다. 이 README가 그 문서를 대체하지 않습니다.

- 문서류는 지정 파일명으로 개별 제출하고, 개발 코드는 ZIP으로 제출합니다.
- 실제 인증키·운영 비밀번호·`.git`·가상환경·캐시·`node_modules`를 포함하지 않습니다.
- 이번 README 통합에서는 ZIP 읽기 검사, 파일 구성·배포 태그·주요 코드 경로 대조, `run-local.sh` 문법 검사를 수행했습니다. 클러스터·실제 Jev·전체 서비스 종단을 신규 실행하지 않았습니다.
