# 건설기준 디지털 아카이브

국가건설기준 KDS·KCS를 책자와 개정판별로 찾아보고 비교할 수 있도록 정리하는 연구 프로젝트입니다. 국가건설기준센터의 공식 GitHub 조직은 아닙니다.

## 데이터

| 자료 | 내용 |
| --- | --- |
| [KDS 설계기준](https://github.com/Hajiie/KCSC/tree/main/data/KDS) | 책자별 최신 Markdown과 보관된 개정판 |
| [KCS 표준시방서](https://github.com/Hajiie/KCSC/tree/main/data/KCS) | 책자별 최신 Markdown과 보관된 개정판 |
| [수집 상태](https://github.com/Hajiie/KCSC/blob/main/data/_inventory/api_tracking.json) | 보관 완료, API 본문 부재, 변환 검토 상태 |

Markdown에는 표를 보존하고, 그림과 식에 포함된 이미지 원본을 함께 제공합니다. 판본별 절 색인어와 절·식·표·그림 참조관계는 각 책자의 `revisions/`에 JSON으로 기록합니다.

## 개정 이력

[국가건설기준센터 API](https://kcsc.re.kr/support/api)로 현행판을 조회합니다. 새 개정판은 기존 파일을 덮어쓰지 않고 추가합니다. API로 본문을 조회할 수 없는 과거 판본은 개정 정보만 기록합니다. 설계·시공에 인용할 때는 공식 원문과 시행일을 확인하세요.
