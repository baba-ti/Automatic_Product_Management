# Automatic Product Management

**n8n 기반 ERP 데이터 조회 자동화**

매장 운영자가 상품·재고·주문·매출을 Slack이나 n8n Chat에서 한국어로 조회하는 워크플로입니다. 질문에 맞는 DB 테이블을 찾고 PostgreSQL 쿼리를 생성해, 조회 결과를 한국어로 전달합니다.

## ERP 운영 활용 예시

| 업무 | 자연어 질문 예시 |
| --- | --- |
| 재고 점검 | “가용 재고가 10개 미만인 상품을 알려줘.” |
| 주문 현황 확인 | “이번 달 주문을 상태별로 몇 건씩 받았는지 알려줘.” |
| 매출 집계 | “최근 7일간 결제 완료 주문 금액을 날짜별로 합산해줘.” |

예시 데이터는 Supabase PostgreSQL에 저장된 가상 판매 데이터입니다. 운영 DB에 적용할 때는 주문 상태, 취소·환불 포함 여부, 집계 날짜 기준을 해당 업무에 맞게 설정합니다.

## 아키텍처

![n8n 입출력 채널과 DB 조회 흐름](docs/images/architecture.svg)

- **채널 연결** · n8n Chat, Slack, 다른 n8n 워크플로의 요청을 공통 형식으로 변환
- **스키마 기반 SQL 생성** · 질문에 필요한 테이블과 컬럼을 확인한 뒤 PostgreSQL 조회 쿼리 생성
- **읽기 전용 조회** · 실행 전 SQL을 검사하고 결과를 최대 100행으로 제한. 실제 접근 권한은 PostgreSQL 읽기 전용 계정으로 제어.
- **답변 전달** · 조회 결과를 한국어로 정리해 Slack으로 보내거나, Chat·호출 워크플로에 반환

## 빠른 시작

기존 PostgreSQL을 사용하는 경우 조회 범위와 업무 규칙을 해당 DB에 맞게 조정합니다.

### 1. n8n에 가져오기

1. **Import from File** → [product_management.json](product_management.json) 선택
2. 아래 인증·채널 설정 연결
3. Chat에서 질문 → DB 직접 조회 결과와 비교
4. Slack 등 사용할 채널 테스트 후 워크플로 게시·활성화

| 노드                                            | 설정                                 |
| ----------------------------------------------- | ------------------------------------ |
| `List Tables` · `Get Schema` · `Run Read Query` | 읽기 전용 Postgres 인증              |
| `Table Model` · `SQL Model` · `Answer Model`    | OpenAI 인증 · 모델 접근 권한         |
| `Slack Input` · `Reply Slack`                   | Slack 인증                           |
| `Slack Input`                                   | 수신 채널 · Slack 앱 이벤트 구독 URL |

- Chat만 사용: Slack Trigger 비활성화 가능
- Python `.env`와 n8n Credentials: 각각 별도 설정
- Hosted Chat: 기본 비공개 / 링크 공유 시 인증·공개 범위 설정

### 2. 사용자 DB에 맞게 조정

| 항목           | 변경·확인 내용                                       |
| -------------- | ---------------------------------------------------- |
| 연결·조회 범위 | DB 주소, `public` 스키마 조건, 허용 테이블           |
| 구조·업무 규칙 | 컬럼·관계 설명, 매출 계산, 취소·환불·날짜 기준       |
| 권한·채널      | 사용자별 조회 범위, 민감 필드, 입력 변환·응답 목적지 |
| 다른 DB 종류   | 해당 DB 노드, SQL 문법·조회 로직                     |

- PostgreSQL 기준 구성 / Supabase로 데이터 이전은 필수 아님
- 테이블·컬럼 자동 조회와 업무 의미의 정확한 해석은 별개
- 실제 구조에 따라 프롬프트·쿼리·필요한 노드 수정 후 결과 검증

<details>
<summary>예시 DB·샘플 데이터 준비 — 기존 DB 사용 시 생략</summary>

```powershell
git clone https://github.com/baba-ti/Automatic_Product_Management.git
cd Automatic_Product_Management
uv sync --locked --python 3.12
```

- 별도 n8n 인스턴스 필요 / 위 명령은 Python 의존성만 설치
- 루트 `.env` 생성 / 아래 예시값을 실제 연결 정보로 교체
- DB 주소: Supabase **Connect** 화면 기준 / 비밀번호 예약 문자 URL 인코딩

```dotenv
SUPABASE_DATABASE_URL=postgresql://YOUR_DB
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
```

1. `create_tables_for_supabase.ipynb`를 `.venv` 커널로 실행 → 테이블 생성
2. 아래 명령으로 샘플 데이터 삽입

```powershell
uv run python insert_tables_for_supabase.py
```

- 생성 목표: 고객 150명 · 상품 300개 · 주문 500건 · 문의 80건 및 연관 데이터
- 날짜: 실행한 달 기준 / 실제 추가량: 기존 데이터·실행 결과에 따라 달라짐
- **테스트 DB에서 실행: 실제 데이터 쓰기 및 OpenAI API 비용 발생**
- 감정·에이전트·응답 추적 기록: 실제 분석 결과가 아닌 가상 예시

</details>

## 현재 예시 DB 구조

![예시 판매 DB 구성](docs/images/database-architecture.svg)

- 정의 기준: 테이블 생성 노트북의 **26개 테이블 · 21개 인덱스** / 실제 DB 상태는 별도 확인
- 구성: 고객·상품·주문·결제·배송·반품·문의·상담 및 AI 기록
- 주요 연결: `users → orders → order_items → products`
- 대표 컬럼: `orders.order_date` · `orders.total_amount` · `orders.order_status`
- AI 기록 테이블의 존재와 실제 분석·에이전트 기능의 실행은 별개

## 다른 채널 연결

- **Execute Sub-workflow**로 호출 / 완료 대기 / 실행당 요청 1개
- 필수 입력: `question` / `channel` 기본값: `external`
- 외부 채널: 반환된 `answer`를 호출자의 전송 노드에 연결
- `channel=slack`: `replyTo`에 채널 ID 필수, 이 워크플로에서 직접 전송
- 채널·목적지: 신뢰할 수 있는 호출자가 설정

```json
{
  "question": "이번 달 주문은 몇 건인가요?",
  "channel": "telegram",
  "replyTo": "destination-id",
  "userId": "user-id",
  "sessionId": "session-id"
}
```

- 반환 필드: `answer` · `output` · `channel` · `replyTo` · `userId` · `sessionId`
- `output`: Chat 표시용 답변 / `sessionId`: 전달만 수행, 대화 메모리 없음
- 중간 처리 교체: `Request Context` 유지, 최종 처리 결과를 `{"text":"답변"}` 또는 `{"output":"답변"}` 한 항목으로 반환

## 파일 구성

| 파일                                                                 | 역할                    |
| -------------------------------------------------------------------- | ----------------------- |
| [product_management.json](product_management.json)                   | n8n 가져오기용 워크플로 |
| [create_tables_for_supabase.ipynb](create_tables_for_supabase.ipynb) | 테이블·관계·인덱스 생성 |
| [insert_tables_for_supabase.py](insert_tables_for_supabase.py)       | 샘플 데이터 생성·저장   |
| [pyproject.toml](pyproject.toml) · [uv.lock](uv.lock)                | Python 의존성·버전 관리 |
| [docs/images/](docs/images/)                                         | 아키텍처 SVG·PNG        |
