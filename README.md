# 999929430
MBTI를 입력해보세요...
# MBTI 대상 추천

MBTI를 입력하면 그 성향을 가장 잘 표현하는 **동물 · 물건 · 장소**를 하나씩 골라 주는 작은 웹앱이에요.

## 구성

| 파일 | 역할 |
| --- | --- |
| `main.py` | FastAPI 서버. 16가지 유형 데이터와 추천 API |
| `index.html` | 화면 (HTML/CSS/JS 한 파일) |
| `requirements.txt` | 파이썬 의존성 |

## 실행

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

브라우저에서 http://127.0.0.1:8000 을 열어요.

## API

- `GET /api/recommend/{mbti}` : 예) `/api/recommend/infp`
- `GET /api/types` : 지원하는 16가지 유형 목록

## 확장 아이디어

- `DATA`에 음식, 음악, 색상 등 카테고리 추가
- 유형별 결과를 이미지로 저장하거나 링크로 공유
