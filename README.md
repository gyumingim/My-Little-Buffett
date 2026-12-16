# My Little Buffett

OpenDART(전자공시) 재무제표로 한국 상장기업을 **버핏식 지표로 채점**하는 웹 (2025-12). FastAPI + SvelteKit.

> ⚠️ **지금 `main` 에는 동작하는 웹이 없다.** 2025-12-27 에 다시 만들려고 코드를 모두 지웠고, 자료 수집 스크립트(`.dummy/`)만 남아 있다.
> 동작하던 마지막 버전은 태그 **`v1-last-working`** 에 있다. 이어서 개발한다면 여기서 시작한다.

## 동작하던 버전 실행

Python 3.11+, Node.js 18+, [OpenDART API 키](https://opendart.fss.or.kr)(무료)가 필요하다.

```bash
git clone https://github.com/gyumingim/My-Little-Buffett.git && cd My-Little-Buffett
git checkout -b dev v1-last-working

# 백엔드
cd backend
python -m venv venv && source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                 # DART_API_KEY=발급받은 키
python -m app.main                                   # http://localhost:8000/docs

# 프론트엔드 (다른 터미널)
cd frontend
npm install && npm run dev                           # http://localhost:5173
```

## 채점 기준 (그 버전의 README 와 커밋 기준)

| 지표 | 보는 것 |
|---|---|
| 현금 창출 | 영업활동현금흐름이 당기순이익보다 큰가 |
| 이자보상배율 | 영업이익 ÷ 이자비용. 3 이상 안전, 1 미만 위험 |
| 영업이익 성장률 | 전년 대비 증가율 |
| 희석 가능 물량 | 전환사채 주식 수 ÷ 총 주식 수 |
| 내부자 순매수 | 최근 6개월 임원 장내 매수 |

이후 ROIC, 영업이익률, 유보율 등이 추가됐고 S ~ F- 18단계 등급을 매긴다.

## 구조 (`v1-last-working`)

| 경로 | 내용 |
|---|---|
| `backend/shared/api/dart_client.py` | OpenDART 호출 |
| `backend/shared/utils/parsers.py` | 재무제표 해석. 회사마다 항목 이름이 달라 가장 손이 많이 간 부분 |
| `backend/features/indicators/` | 지표 계산과 등급 |
| `backend/shared/cache/sqlite_cache.py` | 결과 저장 (`backend/data/cache.db`) |
| `frontend/src/routes/` | 기업 상세, 비교, 골라내기(screener) 화면 |

계산 방법을 바꾸면 `backend/data/cache.db` 를 지워야 새 값이 나온다.

## `main` 에 남은 것

- `.dummy/get_stock_data.py`: 기업 목록을 돌며 재무 자료를 `json/` 에 저장한다
- `.dummy/const.py`: API 주소와 기업 목록. **API 키 자리는 비워 두었으니** 자기 키를 넣는다

## 이어서 할 일

1. `v1-last-working` 을 되살릴지 새로 만들지 정하기
2. 연결재무제표가 없는 회사와 항목 이름이 다른 회사의 해석 오류 확인
3. 지표 점수가 실제 수익률과 관계가 있는지 과거 자료로 검증 (아직 안 함)

투자 권유가 아니다. 점수는 검증되지 않았다.
