# 온톨로지 기초 — 실습 파일

판다스 스튜디오 유튜브 **「온톨로지 기초」** 시리즈(인프런 무료강의와 같은 영상)의 실습 노트북과 데이터입니다.
표 데이터를 RDF 트리플로 바꾸고, SPARQL로 질문하고, RDFS·OWL로 추론하고, SHACL로 검증하는 과정을 파이썬으로 따라 합니다.

- 📺 유튜브 재생목록: https://www.youtube.com/playlist?list=PLD9lVvB6aFH0
- 📖 이론 자료(위키독스 책): https://wikidocs.net/book/20789
- 🎓 인프런 무료강의: <!-- TODO 인프런 강의 주소 (공개 후) -->

## 영상과 노트북

| 파트 | 실습 영상 | 노트북 | 다루는 내용 |
|---|---|---|---|
| 1. RDF | #4 첫 지식 그래프 만들기 · #5 표 두 줄이 트리플 14개로 | `Part1_tabular_to_rdf[Lab].ipynb` | uv 환경, Graph·Namespace, 데이터프레임 → 트리플, Turtle 저장, 기존 온톨로지 불러오기 |
| 2. SPARQL | #8 그래프에 첫 질문 던지기 · #9 정규식부터 경로 탐색까지 | `Part2_sparql_query[Lab].ipynb` | SELECT·FILTER, lang, REGEX, OPTIONAL, 집계, 프로퍼티 경로 |
| 3. RDFS | #13 교통 온톨로지 스키마 실습 | `Part3_rdfs_vocabulary[Lab].ipynb` | 클래스·속성 계층, domain·range, 타입 추론 |
| 4. OWL | #17 owlrl 역관계 추론 실습 | `Part4_owl_reasoning[Lab].ipynb` | 역관계·전이 공리, owlrl 추론 |
| 5. SHACL | #20 pySHACL 실습 · #21 한 번에 이어 보기 | `Part5_shacl_governance[Lab].ipynb` | 형상 검증, 검증 보고서, 실습 1·2·3과 종합 채점 |

영상 번호(#N)는 재생목록 순서와 같습니다. 이론 편(#0~3, 6~7, 10~12, 14~16, 18~19)도 재생목록에서 볼 수 있습니다.

## 폴더 구성

```
ontology-basic/
├── Part1_tabular_to_rdf[Lab].ipynb
├── Part2_sparql_query[Lab].ipynb
├── Part3_rdfs_vocabulary[Lab].ipynb
├── Part4_owl_reasoning[Lab].ipynb
├── Part5_shacl_governance[Lab].ipynb
├── data/
│   ├── s02_transport_240.csv          # 교통 운행 기록 240건 (교육용 가상 데이터)
│   ├── s02_transport_dictionary.csv   # 열 설명
│   └── transport_ontology.ttl         # 교통 온톨로지 (Turtle)
├── LICENSE
├── pyproject.toml                     # 의존성: rdflib, pyshacl, pandas, owlrl, ipykernel
└── uv.lock
```

노트북은 `data/` 폴더를 같은 위치(또는 상위 폴더)에서 자동으로 찾습니다. 영상처럼 노트북과 `data/`를 한 폴더에 두면 됩니다.

## 실행 방법

### uv 사용 (영상과 같은 방법)

```bash
git clone https://github.com/pandas-studio/ontology-basic.git
cd ontology-basic
uv sync          # .venv 생성 + 의존성 설치 (Python 3.12)
```

VS Code(또는 Cursor, Antigravity)에서 폴더를 열고, 노트북 오른쪽 위에서 커널로 `.venv`를 선택한 뒤 위에서부터 실행하세요.
uv 설치: https://docs.astral.sh/uv/getting-started/installation/

### pip 사용

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install "rdflib>=7,<8" "pyshacl>=0.29,<1" "pandas>=2.2" "owlrl>=7.1" ipykernel
```

ZIP으로 받으려면 위쪽 초록색 **Code → Download ZIP**을 누르세요.

## 참고

- `data/`의 운행 기록은 강의용으로 만든 가상 데이터입니다.
- 노트북에는 실행 결과가 함께 저장되어 있어, 실행하지 않고도 영상과 같은 출력을 확인할 수 있습니다.
- 질문은 유튜브 댓글이나 이 저장소의 Issues에 남겨 주세요.
- 라이선스: [MIT](LICENSE)

---

Crafted with 🐼 by Pandas Studio
