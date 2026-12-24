![Suhyeon Oh · Data Mining, Recommender Systems, Backend Engineering](./assets/header.svg)

**시계열 분석과 추천 시스템에 관심이 있는 오수현입니다.**<br>
학부에서는 주가의 추세 전환을 예측했고, 졸업 후에는 Java와 Spring으로 채용 플랫폼과 쇼핑몰을 개발했습니다. 최근에는 텍스트에서 필요한 정보를 검색하고, 이를 시계열이나 사용자 행동 데이터와 결합하는 방법에 관심을 두고 있습니다.

[금융 시계열 예측](https://github.com/SsuhyunO/GA-TA-ESN-Model)　·　[채용공고 추천](https://github.com/SsuhyunO/First-day-project)　·　[쇼핑몰 개발과 배포](https://github.com/SsuhyunO/K-Market)

## 주요 프로젝트

### [GA-TA-ESN](https://github.com/SsuhyunO/GA-TA-ESN-Model) · 주가 추세 전환 예측과 매매 전략 비교

**추세 전환을 예측해 매매하면 주식을 계속 보유할 때보다 손실을 줄일 수 있을까?**

4인 캡스톤디자인에서 데이터 전처리부터 모델 학습과 백테스트까지 직접 구현했습니다. 유전 알고리즘으로 기술적 지표의 매개변수를 조정하고, CPM으로 찾은 고점과 저점을 바탕으로 다음 거래일의 전환점을 예측하도록 Echo State Network(ESN)를 학습시켰습니다.

미국 주식 10종목에 확장 윈도우 워크포워드 검증을 적용했습니다. 종목별로 5개 구간을 평가한 결과, 단순 보유가 손실을 낸 **14개 구간 모두**에서 ESN 전략의 수익률이 더 높았습니다. 반면 단순 보유가 수익을 낸 36개 구간에서는 4개 구간에서만 앞섰습니다.

![전체 50개 구간의 평균 수익률은 ESN 6.53%, XGBoost 4.91%, 단순 보유 19.42%입니다. 단순 보유 손실 구간과 수익 구간을 나눠 비교했습니다.](./assets/returns.svg)

<sub>단순 보유 수익률을 기준으로 구간을 나눴습니다. 각 값은 종목별 테스트 구간 수익률의 산술평균이며, 연환산하지 않았습니다.</sub>

**검증 과제**　전체 기간에서 전환점을 먼저 찾아 일부 학습 정답에 이후 가격이 반영됐을 가능성이 있습니다. 학습 구간 안에서만 정답을 다시 만든 뒤, 금융 뉴스에서 찾은 유사 사건과 당시의 시장 반응을 활용하면 매수 신호의 지연이 줄어드는지 확인하고 싶습니다.

[실험 설계와 한계](https://github.com/SsuhyunO/GA-TA-ESN-Model/blob/main/docs/EXPERIMENT.md) · [10종목 결과](https://github.com/SsuhyunO/GA-TA-ESN-Model/tree/main/results/capstone) · [추가 실험](https://github.com/SsuhyunO/GA-TA-ESN-Model/tree/main/results/additional_experiments)

### [첫출근](https://github.com/SsuhyunO/First-day-project) · 맞춤형 채용공고 추천과 지원 관리

팀원들과 함께 이력서·자기소개서와 채용공고를 Spring AI로 벡터화하고 pgvector로 코사인 유사도를 계산했습니다. 희망 직무·보유 기술·경력에 따른 점수에 유사도 점수를 더해 추천 순위를 정했습니다.

저는 기업의 공고 작성부터 구직자의 지원·취소·재지원까지 상태 변화를 관리하는 백엔드를 구현하고, LLM으로 공고 문장을 다듬는 기능을 개발했습니다.

**후속 질문**　사용자별로 공고 조회와 지원 이력의 중요도를 학습하면 추천 순위가 어떻게 달라질까?

[유사도 계산 코드](https://github.com/SsuhyunO/First-day-project/blob/main/src/main/java/kr/co/firstdayproject/service/ai/PersonalizedJobRecommendationService.java#L43-L53) · [추천 순위 산정 코드](https://github.com/SsuhyunO/First-day-project/blob/main/src/main/java/kr/co/firstdayproject/service/job/JobService.java#L246-L254)

### [K-Market](https://github.com/SsuhyunO/K-Market) · 쇼핑몰 백엔드와 배포

회원가입과 첫 구매 시 쿠폰이 발급되고 사용자에게 알림이 전달되도록 구현했습니다. GitHub Actions로 AWS Lightsail 배포를 자동화하고, Nginx와 MySQL을 구성했습니다. 배포 후에는 상품 이미지 경로와 관리자 설정 오류를 수정했습니다.

[API 문서](https://github.com/SsuhyunO/K-Market/blob/main/docs/API.md)

## 사용 기술

| 분야 | 기술 |
| :--- | :--- |
| 데이터 분석·모델링 | Python, NumPy, pandas, scikit-learn, TA-Lib, DEAP |
| 검색·추천 | Spring AI, PostgreSQL, pgvector |
| 백엔드 | Java, Spring Boot, Spring Security, JPA, MySQL |
| 배포·운영 | GitHub Actions, AWS Lightsail, Nginx |

## 학력 및 교육

- **국립부경대학교** · 컴퓨터공학전공 학사 · 2020.03 – 2026.02 · GPA 3.91 / 4.5
- **그린컴퓨터아카데미 부산** · 2026.04 – 2026.09<br>
  AI UX 전략과 RAG 인프라 기반 지능형 웹 서비스(Java Spring) 양성 과정
