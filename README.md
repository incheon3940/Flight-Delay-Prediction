

# Flight-Delay-Prediction

## 항공편 지연 여부 예측 및 주요 영향 요인 분석

2026년 데이터 분석 기말 프로젝트

## 1. 프로젝트 개요

항공편 출발 이전에 확인 가능한 운항정보를 활용하여
15분 이상의 도착 지연 여부를 예측하고,
지연 예측에 중요한 입력 변수를 분석하는 프로젝트이다.

## 2. 데이터셋

- 데이터명: 2015 Flight Delays and Cancellations
- 데이터 출처: Kaggle
- 원본 데이터: 5,819,079건
- 전처리 데이터: 5,714,008건
- 머신러닝 분석 표본: 500,000건
- 학습 데이터: 400,000건
- 테스트 데이터: 100,000건

[Dataset Link](https://www.kaggle.com/datasets/usdot/flight-delays)

## 3. 개발 환경 및 사용 라이브러리

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- KaggleHub

## 4. 분석 과정

1. 데이터 수집 및 전처리
2. 주요 변수 기술통계량 분석
3. 탐색적 데이터 분석 (EDA)
4. Pearson 상관계수 분석
5. 입력 변수 추가에 따른 성능 비교
6. 머신러닝 모델 학습 및 평가
7. Confusion Matrix 분석
8. Feature Importance 분석

## 5. 데이터 전처리

- 결항 및 회항 항공편 제외
- 도착 지연시간 결측치 제거
- 예정 출발시간 변수 생성
- 범주형 변수 One-Hot Encoding
- 수치형 변수 StandardScaler 적용
  (Logistic Regression)
- 클래스 불균형을 고려한 가중치 적용
- 출발 이후 확인되는 입력 변수 제외

### Target 변수

- 0: 도착 지연시간 15분 미만
- 1: 도착 지연시간 15분 이상

## 6. 탐색적 데이터 분석 (EDA)

- 월별 항공편 지연율
- 요일별 항공편 지연율
- 예정 출발시간별 지연율
- 항공사별 지연율
- 출발공항별 지연율
- 운항거리 구간별 지연율
- 요일 및 출발시간대별 지연율
- 월 및 출발시간대별 지연율
- 주요 변수 간 상관계수

## 7. 입력 변수 구성별 성능 비교

| Feature Set | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Model A (Basic) | 0.5766 | 0.2409 | 0.5930 | 0.3427 |
| Model B (+ Airline) | 0.5884 | 0.2491 | 0.6016 | 0.3523 |
| Model C (+ Airports) | 0.5959 | 0.2563 | 0.6159 | 0.3619 |

항공사 및 출발·도착공항 정보를 추가함에 따라
Logistic Regression의 예측 성능이 향상되었다.

## 8. 머신러닝 모델별 성능 비교

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Dummy Baseline | 0.8139 | 0.0000 | 0.0000 | 0.0000 |
| Logistic Regression | 0.5959 | 0.2563 | 0.6159 | 0.3619 |
| Decision Tree | 0.6020 | 0.2600 | 0.6168 | 0.3658 |
| Random Forest | 0.6087 | 0.2626 | 0.6100 | 0.3672 |

F1-score가 가장 높은 Random Forest를 최종 모델로 선정하였다.

## 9. Confusion Matrix

Random Forest 모델의 테스트 결과

| Actual / Predicted | Normal | Delayed |
|---|---:|---:|
| Normal | 49,515 | 31,874 |
| Delayed | 7,258 | 11,353 |

- 전체 테스트 데이터: 100,000건
- 지연 항공편 재현율: 약 61.0%
- 정밀도: 약 26.3%

## 10. Feature Importance

| 순위 | Feature | Importance |
|---:|---|---:|
| 1 | DEP_HOUR | 0.2972 |
| 2 | AIRLINE | 0.2131 |
| 3 | ORIGIN_AIRPORT | 0.1616 |
| 4 | MONTH | 0.1391 |
| 5 | DESTINATION_AIRPORT | 0.1348 |
| 6 | DAY_OF_WEEK | 0.0382 |
| 7 | DISTANCE | 0.0160 |

예정 출발시간, 항공사 및 출발공항의 중요도 합은
전체의 67.20%를 차지하였다.

## 11. 결론

- 항공사 및 공항 정보 추가에 따른 예측 성능 향상
- Random Forest의 F1-score가 가장 높게 나타남
- 예정 출발시간이 가장 높은 변수 중요도를 나타냄
- 출발 전 운항정보를 활용한 지연 예측 가능성 확인

## 12. 연구의 한계점

- 2015년 미국 항공편 데이터에 한정
- 기상정보 및 실시간 공항 혼잡도 미반영
- 낮은 정밀도 및 높은 오탐 비율
- 미래 시점의 항공편에 대한 독립적인 검증 부족

## 13. 실행 방법

1. Google Colab에서 Flights_Project_Final.ipynb 열기
2. KaggleHub를 통해 데이터셋 다운로드
3. 런타임에서 모든 셀 실행
4. 분석 결과 및 시각화 확인

## 14. 생성형 AI 활용

OpenAI ChatGPT를 활용하여 데이터 전처리,
분석 코드 검토, 오류 수정, 모델 구성 및
분석 결과 해석을 보조하였다.
