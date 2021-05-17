# Anomaly  / Outlier 단어 의미 차이에 대해 기술

# Anomaly
컴퓨터 시스템 상에서 정상적인 데이터와 다소 차이가 있는 데이터를 의미

# 학습 시 비정상 sample의 사용 여부 및 Label 유무에 따른 분류
## 1. Supervised Anomaly Detection
-. 학습 데이터 셋에 정상, 비정상 데이터와 레이블이 모두 존재하는 경우
-. 현장에서는 비정상 샘플의 발생 빈도가 현저히 적기 때문에 Class-Imbalance(불균형) 문제를 겪게 됨
-. 이러한 문제를 해결하기 위해 Data Augmentation, Loss function, batch sampling 등의 연구가 진행 중
-. 장점 : 양/불 판정 정확도가 높다
-. 단점 : 비정상 샘플을 취득하는데 시간과 비용이 많이 든다. Class-Imbalance 문제를 해결해야 한다

## 2. Semi-supervised(One-Class) Anomaly Detection
-. Class-Imbalance가 매우 심한 경우 정상 데이터 만을 이용해서 모델을 학습함
-. 정상 샘플들을 둘러싸는 discriminative boundary를 설정하고 이 boundary를 최대한 좁혀 밖에 있는 샘플들을 모두 비정상으로 간주
-. 장점 : 정상 샘플만 있어도 학습이 가능함.
-. 단점 : Supervised Anomaly Detection과 비교하였을 때 상대적으로 양/불 판정 정확도가 떨어짐



# Anomaly 의 종류
- Point Anomaly : 딱 하나의 데이터 포인트만 문제
- Collective anomaly : 복수의 데이터 포인트가 문제
- Contextual anomaly : 맥락을 고려했을 때 문제

# Anomaly detection 의 문제
- 상황에 따라 정상이 비정상일 수 있으므로 맥락을 고려해야 함
- Anomaly 데이터는 굉장히 적고 정상 데이터가 훨씬 많다.
- 지금까지 보지 못한 anomaly가 등장할 수 있다.
