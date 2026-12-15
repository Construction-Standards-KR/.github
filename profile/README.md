# 건설기준 디지털 아카이브

국가건설기준 KDS·KCS를 책자와 판본별로 읽고 비교할 수 있도록 공개하는 연구 프로젝트입니다. Markdown 본문과 원본 이미지, 절별 색인어, 절·식·표·그림 참조관계를 제공합니다. 국가건설기준센터의 공식 GitHub 조직은 아닙니다.

## 바로 시작하기

- 브라우저에서 [KDS 설계기준](https://github.com/Construction-Standards-KR/KCSC/tree/main/data/KDS) 또는 [KCS 표준시방서](https://github.com/Construction-Standards-KR/KCSC/tree/main/data/KCS)를 찾아봅니다.
- LaTeX가 준비된 수식은 판본 본문에 수식으로 표시하고, 나머지 수식은 원본 이미지로 표시합니다. [KDS 31 40 20 예시](https://github.com/Construction-Standards-KR/KCSC/blob/main/data/KDS/KDS314020/latest.md)
- CLI는 `python -m pip install kcsc-tools`로 설치합니다. MCP 클라이언트는 [KCSC-tools 설정 안내](https://github.com/Construction-Standards-KR/KCSC-tools#mcp)를 참고하세요. 조회에는 API 키가 필요하지 않습니다.
- 책자가 없거나 원하는 판본이 보이지 않으면 [수집·보관 상태](https://github.com/Construction-Standards-KR/KCSC/blob/main/data/_inventory/api_tracking.json)를 확인합니다.

## 저장소

| 저장소 | 역할 |
| --- | --- |
| [KCSC](https://github.com/Construction-Standards-KR/KCSC) | 판본별 Markdown·이미지·색인어·참조관계 보관 |
| [KCSC-tools](https://github.com/Construction-Standards-KR/KCSC-tools) | 책자, 판본, 절을 검색하고 조회하는 CLI·MCP |
| [KCSC-pipeline](https://github.com/Construction-Standards-KR/KCSC-pipeline) | KCSC API 수집, 정기 실행, 검증된 결과 발행 |
| [KCSC-compiler](https://github.com/Construction-Standards-KR/KCSC-compiler) | API 응답을 읽을 수 있는 판본별 자료로 변환하고 검증 |

새 개정판은 기존 판본을 덮어쓰지 않고 추가합니다. API에 본문이 없거나 검증을 통과하지 못한 판본은 보관 여부와 사유를 목록에 남깁니다. 설계·시공에 적용할 때는 [국가건설기준센터](https://www.kcsc.re.kr)의 공식 원문과 적용일을 확인하세요.
