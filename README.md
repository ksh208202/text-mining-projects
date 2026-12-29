# 텍스트 마이닝 프로젝트

2026학년도 1학기 「텍스트 마이닝」 수업에서 진행한 한국어 텍스트 분석 프로젝트 2개를 정리한 저장소입니다.
수업에서 배운 형태소 분석, 카운트·TF-IDF 기반 문서 표현, 코사인 유사도, 토픽 모델링을 실제 공개 데이터에 적용했습니다.

## 프로젝트

| | 프로젝트 | 데이터 | 사용 기법 |
|---|---|---|---|
| 01 | [영화 리뷰 장르별 키워드 및 유사도 분석](01_nsmc-genre-keywords/) | NSMC 영화 리뷰 1,000건 | Okt 형태소 분석, TF-IDF, 코사인 유사도, 워드클라우드 |
| 02 | [공개청원 텍스트마이닝: 시민 요구의 주요 쟁점 분석](02_petition-topic-modeling/) | 행정안전부 공개청원 3,762건 | Okt 명사 추출, TF-IDF, 코사인 유사도, LDA 토픽모델링 |

## 실행 환경

```bash
pip install -r requirements.txt
```

- Python 3.10 이상
- KoNLPy(Okt)를 쓰려면 Java(JDK)가 설치되어 있어야 합니다.
- 그래프의 한글 표시를 위해 나눔고딕(NanumGothic) 폰트가 필요합니다.
- 01 프로젝트는 Google Colab에서 작성했으며, 첫 셀에서 필요한 패키지와 폰트를 설치합니다.

## 폴더 구성

```
text-mining-projects/
├── 01_nsmc-genre-keywords/       # 중간 과제
│   ├── genre_keyword_similarity.ipynb
│   └── outputs/
└── 02_petition-topic-modeling/   # 기말 과제
    ├── petition_text_mining.ipynb
    ├── report.pdf
    ├── data/                     # 원본 데이터는 직접 내려받기
    └── outputs/
```
