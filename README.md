<div align="center">

# Project NOOS

**Muse로 측정한 뇌파와 설문 응답에 맞춰 음악과 실내 조명을 바꾸는 피드백 시스템**

![React](https://img.shields.io/badge/React-263951?style=flat-square) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-2254A3?style=flat-square) ![Python](https://img.shields.io/badge/Python-146858?style=flat-square) ![ACE-Step](https://img.shields.io/badge/ACE--Step-65439D?style=flat-square) ![WiZ](https://img.shields.io/badge/WiZ-984527?style=flat-square)

[실행 방법](#로컬-실행) · [시스템 도식](docs/system-flow-diagrams/README.md) · [운영 가이드](docs/RUNTIME_AND_OPERATIONS.md)

</div>

## 기술 스택

| 영역 | 기술 | 역할 |
| :--- | :--- | :--- |
| [화면](frontend/README.md) | React · Vite · RxJS | Muse 연결, 설문, 행성 선택과 재생 화면 |
| [서버](backend/README.md) | Java 17 · Spring Boot | 분석 요청, 오디오 전달과 WiZ 조명 제어 |
| [상태 분석](ai/README.md) | Python 3.11+ · Pydantic | EEG 상태 추정과 음악·조명 설정 생성 |
| 출력 | ACE-Step · WiZ UDP | 음악 생성과 전구 색상·밝기 동기화 |

## 한 세션의 흐름

사용자는 Muse를 연결하고 설문에 답한 뒤 행성을 선택합니다. 서버는 분석 결과에 따라 음악과 조명 설정을 만들고, 플레이어에서 소리와 빛을 함께 제어합니다.

```mermaid
flowchart TD
  A["Muse EEG · 설문"] --> B["React 플레이어"]
  B --> C["Spring Boot API"]
  C --> D["Python 상태 분석"]
  D --> E["음악 · 조명 계획"]
  E --> F["ACE-Step 음악 생성"]
  E --> G["WiZ 조명 제어"]
```

## 로컬 실행

저장소 루트에서 시작합니다. 전체 세션에는 Muse, 네트워크에서 접근 가능한 ACE-Step 작업자와 WiZ 전구가 필요합니다. [서버 설정](backend/src/main/resources/application.properties)에서 Python 경로와 장치 주소를 실행 환경에 맞추세요. Gemma는 선택 기능이며 기본값은 꺼져 있습니다.

**1. Python 분석 환경 준비** · macOS / Linux

```bash
cd ai
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python -m unittest discover -s tests
```

**2. API 실행** · 새 터미널에서 JDK 17 사용

```bash
cd backend
./gradlew bootRun
```

**3. 플레이어 실행** · 새 터미널에서 Node.js와 npm 사용

```bash
cd frontend
npm install
npm run start
```

[플레이어](http://localhost:3000)에서 연결 상태를 확인합니다. API는 8080번, 선택적인 Gemma 서비스는 8091번 포트를 사용합니다.

## 개발과 검증

| 확인할 항목 | 위치 | 명령 |
| --- | --- | --- |
| 화면 빌드 | `frontend/` | `npm run build` |
| 서버 테스트 | `backend/` | `./gradlew test` |
| 분석 엔진 | `ai/` | `python -m unittest discover -s tests` |

[폴더별 역할](docs/PROJECT_STRUCTURE.md) · [음악 생성 과정](docs/system-flow-diagrams/04-music-generation-flow.mmd) · [조명 동기화와 복원](docs/system-flow-diagrams/05-lighting-sync-restore.mmd)
