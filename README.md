# 사과 품질 예측 - 로지스틱 회귀 기반 품질 분류 분석

**작성자:** 김정우 &nbsp;&nbsp;|&nbsp;&nbsp; **작성일:** 2026-10-06

---

## 📋 요약 (Executive Summary)

- **데이터:** Apple Quality Dataset (Kaggle)
- **규모:** 4,000 관측치 × 9 변수
- **문제 유형:** 이분류 분석 (Binary Classification)
- **종속변수:** `Quality` (`good`, `bad`)
- **최종 모델:** 로지스틱 회귀(Logistic Regression)
- **주요 설명변수:** `Size`, `Sweetness`, `Juiciness`, `Ripeness`, `Weight`, `Acidity`, `Crunchiness`

> 사과의 여러 속성 정보를 바탕으로 품질(`good`/`bad`)을 예측하는 로지스틱 회귀 모델을 구축했습니다. 최종 모델은 **정확도 0.792, AUC 0.868**의 우수한 성능을 보였으며, EDA와 로짓 선형성 검정을 통해 변수 관계의 비선형성까지 반영하였습니다.

---

## 📁 폴더 구조

```text
Apple_quality/
├── 0. 데이터 분석 프로젝트 계획 보고서.md
├── 1. 프로젝트 개요.ipynb               # 데이터 구조 점검, 기술통계량, 품질 점검
├── 2. 탐색적 데이터 분석(EDA).ipynb    # 단변량 분석, 이변량 분석, 변수 선택
├── 3. 모델링 및 결론.ipynb             # 로지스틱 회귀, 가정 검정, 성능 평가
├── Apple_Quality.csv                   # 원본 데이터셋
├── Apple_qtcheck.xlsx                  # 품질 점검 완료 데이터셋
├── Apple_qtcheck_numerical_summary.xlsx
├── Apple_qtcheck_categorical_summary.xlsx
├── Apple_numerical_summary.xlsx
├── Apple_categorical_summary.xlsx
├── LICENSE
├── README.md
└── .git/
```

---

## 🔍 분석 단계

### 1️⃣ 프로젝트 개요 ([1. 프로젝트 개요.ipynb](1.%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EA%B0%9C%EC%9A%95.ipynb))

#### 데이터 개요
- **크기:** 4,000행 × 9열
- **결측치:** 0건
- **중복값:** 0건
- **종속변수:** `Quality` (
  `good`, `bad`)
- **독립변수:** `Size`, `Weight`, `Sweetness`, `Crunchiness`, `Juiciness`, `Ripeness`, `Acidity`
- **식별자 제거:** `A_id` 제거

#### 데이터 구조 분석

| 변수 | 범주/범위 | 해석 |
|---|---|---|
| `Size` | 연속형 | 사과의 크기 |
| `Weight` | 연속형 | 사과 무게 |
| `Sweetness` | 연속형 | 단맛 정도 |
| `Crunchiness` | 연속형 | 아삭함 정도 |
| `Juiciness` | 연속형 | 과즙 함량 |
| `Ripeness` | 연속형 | 익은 정도 |
| `Acidity` | 연속형 | 산도 |
| `Quality` | `good` / `bad` | 최종 품질 라벨 |

#### 기술통계량 주요 결과

- 명목형 변수 `Quality`는 거의 균형 상태를 보였음
  - `good`: 2,004건 (50.1%)
  - `bad`: 1,996건 (49.9%)
- 연속형 변수는 모두 대략 -7 ~ +7 범위의 표준화된 값으로 구성됨
- 모든 연속형 변수는 대칭적이었고, 로그 변환이 필요하지 않음
- 데이터는 이미 정제된 형태로 제공되었으며, 분석에는 표준화된 값들이 그대로 사용되었음

---

### 2️⃣ 탐색적 데이터 분석 (EDA) ([2. 탐색적 데이터 분석(EDA).ipynb](2.%20%ED%83%90%EC%83%89%EC%A0%81%20%EB%8D%B0%EC%96%B4%20%EB%B6%84%EC%84%9D(EDA).ipynb))

#### 단변량 분석

**종속변수 `Quality` 분석**
- 범주 수: 2개 (`good`/`bad`)
- 분포: 거의 균형
- 정확도 기준선: 약 50.1%
- 이 데이터에서 정확도 50.1%는 바닥값(baseline)으로 간주됨

**독립변수 분석**
- 연속형 변수는 모두 단봉 형태이며, 왜도 절대값이 1보다 작아 비대칭성이 약함
- 이상치가 존재하였지만 전체적으로는 표준화 데이터로 보아 변환이 불필요함

#### 이변량 분석

**T검정 (연속형 변수 x 이분형 종속변수)**

| 변수 | 검정방법 | p값 | 결과 | 방향 |
|---|---|---|---|---|
| `Size` | Mann-Whitney U | < 0.001 | 유의 | `bad` < `good` |
| `Sweetness` | Mann-Whitney U | < 0.001 | 유의 | `bad` < `good` |
| `Ripeness` | Welch | < 0.001 | 유의 | `bad` > `good` |
| `Juiciness` | Welch | < 0.001 | 유의 | `bad` < `good` |
| `Weight` | Welch | 0.928 | 차이 없음 | — |
| `Acidity` | Mann-Whitney U | 0.797 | 차이 없음 | — |
| `Crunchiness` | Mann-Whitney U | 0.985 | 차이 없음 | — |

#### 다변량 분석
- 독립변수 간 상관관계 확인 결과, 다중공선성의 문제는 발견되지 않음
- 이를 바탕으로 7개 독립변수를 모두 모델에 투입한 뒤 후진소거법을 적용함

#### 최종 변수 선택

| 채택여부 | 변수 | 근거 |
|---|---|---|
| ✅ | `Size` | 유의한 차이, 품질과 방향성 확인 |
| ✅ | `Sweetness` | 유의한 차이, 품질과 방향성 확인 |
| ✅ | `Juiciness` | 유의한 차이 |
| ✅ | `Ripeness` | 유의한 차이, 단독 비교에서 방향 반전 |
| 🟡 | `Weight` | 단독 비교에서 비유의, 억제효과 가능성 |
| 🟡 | `Acidity` | 단독 비교에서 비유의, 억제효과 가능성 |
| 🟡 | `Crunchiness` | 단독 비교에서 비유의, 비선형 효과 가능성 |
| ❌ | `A_id` | 식별자 역할이므로 제거 |

---

### 3️⃣ 모델링 및 결론 ([3. 모델링 및 결론.ipynb](3.%20%EB%AA%A8%EB%8D%B8%EB%A7%81%20%EB%B0%8F%20%EA%B2%B0%EB%A1%A0.ipynb))

#### 로지스틱 회귀 기준선 모형
- 종속변수는 `good` = 1, `bad` = 0으로 라벨링됨
- 로지스틱 회귀는 `P(Quality = good)`를 예측하는 구조로 설계됨

#### 핵심 해석

| 변수 | 단독 비교 | 기준선 모형 | 판정 |
|---|---|---|---|
| `Size` | p < 0.001 | z = 22.99, p < 0.001 | 유의 |
| `Sweetness` | p < 0.001 | z = 20.94, p < 0.001 | 유의 |
| `Juiciness` | p < 0.001 | z = 18.24, p < 0.001 | 유의 |
| `Ripeness` | p < 0.001 | z = -5.13, p < 0.001 | 유의 |
| `Acidity` | p = 0.797 | z = -13.70, p < 0.001 | 억제효과로 재발견 |
| `Weight` | p = 0.928 | z = 9.40, p < 0.001 | 억제효과로 재발견 |
| `Crunchiness` | p = 0.985 | p = 0.253 | 탈락 후보 |

#### 로짓 선형성 검정 (Box-Tidwell)
- 로지스틱 회귀의 가정 검정을 수행
- 변수별로 비선형 관계가 있는 경우를 진단
- 결과적으로 `Crunchiness`, `Weight`, `Juiciness`, `Acidity`, `Ripeness`, `Size` 순으로 처방이 필요함
- `Sweetness`는 비선형성 문제를 보이지 않아 원본 그대로 유지

#### 최종 모델 선택
- `4_가정반영` 모델을 최종 채택
- 이유: 단순한 간명성보다 로짓 선형성 가정을 반영한 모델이 더 안정적이었기 때문
- 최종 모델의 설명변수 수는 13개(1차항 + 제곱항) 수준으로 구성됨

---

## 📊 최종 모형 성능

### 분류 성능 지표

| 지표 | 값 |
|---|---:|
| 정확도(Accuracy) | 0.792 |
| AUC | 0.868 |
| 정밀도(Precision) | 0.785 |
| 재현율(Recall) | 0.804 |
| 특이성(Specificity) | 0.779 |

### 해석
- 모델은 기준선 50.1%보다 약 29%p 높은 정확도를 보임
- `good` 사과와 `bad` 사과를 구분하는 능력이 우수함
- 진단 오즈비 14.50으로, `good`라고 판정된 사과가 실제로 `good`일 가능성이 높게 나타남

---

## 🎯 핵심 결과 요약

| 항목 | 내용 |
|---|---|
| 최종 모델 | 로지스틱 회귀 |
| 종속변수 | `Quality` (`good` / `bad`) |
| 모형 성능 | Accuracy 0.792, AUC 0.868 |
| 가장 영향력 큰 변수 | `Size`, `Sweetness`, `Juiciness` |
| 비선형 효과 확인 | `Crunchiness`, `Ripeness`, `Acidity`, `Weight` |
| 결론 | 사과의 품질은 단순 선형 요인보다 여러 속성의 조합과 비선형 관계를 반영해야 잘 설명됨 |

---

## 주요 발견

### 1. 품질 결정의 핵심 요인
- `Size`, `Sweetness`, `Juiciness`가 품질을 결정하는 핵심 요인으로 나타남
- 특히 `Size`의 표준화 계수는 1.214로 가장 큰 영향력을 보였음
- 단맛과 과즙은 `good` 사과에서 강하게 작용하는 요소로 나타남

### 2. 비선형 관계의 중요성
- `Crunchiness`는 T검정에서는 전혀 유의하지 않았지만, 제곱항을 반영한 모델에서는 강한 설명력을 발휘함
- 이는 단순 평균 비교로는 보이지 않는 **U자형 또는 역U자형 관계**가 존재했기 때문
- 이 결과는 고정관념적인 선형 해석을 넘어서, 사과 품질이 극단값에서 더 높게 나타날 수 있음을 시사함

### 3. 익은 정도와 산도의 중요성
- `Ripeness`와 `Acidity`는 단독 비교에서는 반대 방향으로 보였지만, 모델에서는 비선형 효과를 통해 복잡한 관계를 보임
- 과숙할수록 품질이 나빠지며, 산도가 높아질수록 품질이 악화되는 경향이 확인됨

---

## 🧠 모델 해석 및 한계점

### 장점
- 로지스틱 회귀는 예측 결과를 해석하기 쉬움
- 비선형 효과를 가정 검정과 제곱항을 통해 반영 가능
- 품질 결정 요인을 명확히 확인할 수 있음

### 한계점
- 모델 평가가 학습 데이터 기준으로 수행되었기 때문에, 과적합 위험이 존재함
- 변수의 물리적 의미가 표준화된 값으로 제공되므로 실제 단위 해석이 제한됨
- `good` / `bad` 라벨의 기준이 공개되어 있지 않아, 라벨 자체가 사람이 정한 기준일 수 있음
- 인과관계보다는 연관관계 수준의 해석에 그침

---

## 🔧 기술 스택

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.0%2B-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.24%2B-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3%2B-F7931E?logo=scikitlearn&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-0.14%2B-2C5F6E?logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7%2B-11557C?logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12%2B-4C72B0?logoColor=white)

---

## 📚 참고자료

- Kaggle: Apple Quality Dataset
- 원본 데이터: `Apple_Quality.csv`
- 분석 도구: `helpers.py` 기반 품질 점검 및 통계 분석 유틸리티

---

## 🚀 최종 결론

본 프로젝트는 사과 품질을 예측하는 로지스틱 회귀 모델을 구축하고, 단변량 분석, 이변량 분석, 가정 검정, 비선형성 반영을 통해 설명변수의 실제 역할을 정교하게 검토한 사례입니다.

핵심 결론은 다음과 같습니다.

1. **품질은 단순한 크기나 단맛 하나로 결정되지 않는다.**
2. **`Size`, `Sweetness`, `Juiciness`가 핵심 예측 변수다.**
3. **`Crunchiness`, `Acidity`, `Ripeness`는 비선형 효과를 고려해야 의미가 드러난다.**
4. **로지스틱 회귀는 해석 가능성이 높고, 성능도 양호하다.**

따라서 사과의 품질 분류는 단순한 직선 관계가 아니라, 여러 속성의 복합적 조합을 반영하는 모델로 접근하는 것이 가장 적합하다고 판단됩니다.
