[wind_power_forecasting_baseline_readme.md](https://github.com/user-attachments/files/35606417/wind_power_forecasting_baseline_readme.md)
# 🌬️ 풍력 발전량 예측 베이스라인 (Wind Power Forecasting Baseline)

기상청 예보 데이터(LDAPS/GFS)와 캘린더 변수를 활용하여 KPX 발전그룹 3곳(`kpx_group_1`, `kpx_group_2`, `kpx_group_3`)의 시간대별 **풍력 발전량(kWh)**을 예측하는 회귀 모델링 프로젝트입니다.

---

## 📌 프로젝트 개요 (Overview)

- **목표**: 기상 수치예보 모델 및 시계열 특성을 활용한 시간대별 풍력 발전량(kWh) 예측
- **입력 데이터 (Input)**:
  - 예측 시점별 LDAPS / GFS 격자 기상 예보 데이터 (격자별 평균 집계)
  - 시간/요일/월 및 주기성 삼각함수(Sin/Cos) 캘린더 피처
- **예측 타겟 (Output)**:
  - `kpx_group_1`, `kpx_group_2`, `kpx_group_3` 발전그룹의 시간대별 발전량 (kWh)
- **주요 모델**:
  - 그룹별 개별 회귀 모델 학습 (`LGBMRegressor` / `RandomForestRegressor`)
  - 발전그룹별 설비 용량(Capacity) 기반의 상/하한선 클리핑(Clipping) 적용

---

## 📊 발전그룹별 설비 용량 (Capacity)

물리적으로 발전량이 0 미만이 되거나 최대 설비 용량을 초과할 수 없으므로, 예측값은 각 그룹의 설비 용량 범위 $[0, \text{Capacity}]$ 내로 클리핑됩니다.

| 발전 그룹 | 설비 용량 (Capacity, kWh) |
| :--- | :---: |
| `kpx_group_1` | 21,600 |
| `kpx_group_2` | 21,600 |
| `kpx_group_3` | 21,000 |

> **참고**: 각 발전그룹은 데이터 수집 기간(Label 결측 여부)이 상이하므로 그룹별 유효 데이터만 필터링하여 각각 독립된 모델로 학습합니다.

---

## 🛠️ 주요 파이프라인 (Pipeline)

### 1. 데이터 로드 및 전처리
- 압축 해제 및 기상 예보(`ldaps_train`, `gfs_train`, `ldaps_test`, `gfs_test`), 정답 레이블(`train_labels`), 제출 포맷(`sample_submission`) 로드
- 일시(`forecast_kst_dtm`, `kst_dtm`) 컬럼을 Datetime 객체로 변환

### 2. 피처 엔지니어링 (Feature Engineering)
1. **기상 예보 공간 집계 (Spatial Aggregation)**:
   - 예측 시각(`forecast_kst_dtm`) 기준으로 다중 격자 수치형 변수들의 평균(`mean`)을 산출
   - 메타 컬럼(`grid_id`, `latitude`, `longitude`, `data_available_kst_dtm`) 제외 후 병합
2. **캘린더 & 주기성 변수 (Calendar & Cyclic Features)**:
   - 기본 시계열: `month`, `day`, `hour`, `dayofweek`, `is_weekend`
   - 주기성(Sin/Cos) 변환:
     - $\text{hour\_sin} = \sin(2\pi \times \text{hour} / 24)$
     - $\text{hour\_cos} = \cos(2\pi \times \text{hour} / 24)$
     - $\text{month\_sin} = \sin(2\pi \times \text{month} / 12)$
     - $\text{month\_cos} = \cos(2\pi \times \text{month} / 12)$

### 3. 모델 학습 및 검증
- **사용 모델**: `LightGBM Regressor` (최종 제출용) 및 `RandomForest Regressor` (교차 검증/비교용)
- **검증 방식**: 2024년 이전 데이터로 학습 후, 2024년 1년치 데이터로 OOS(Out-of-Sample) 검증
- **평가 지표**: 설비 용량 대비 상대 오차율(NMAE)
  $$\text{오차율(\%)} = \frac{|\text{예측값} - \text{실제값}|}{\text{설비용량}} \times 100$$
  - *베이스라인 검증 기준 평균 오차율 약 **10.26%** 기록*

### 4. 예측값 후처리 및 제출 파일 생성
- 음수 예측값 및 용량 초과값 클리핑: `np.clip(pred, 0, CAPACITY_KWH[target])`
- `baseline_submit.csv` 포맷으로 내보내기

---

## 📁 디렉토리 구조 (Directory Structure)

```text
├── data/
│   ├── train/
│   │   ├── train_labels.csv
│   │   ├── ldaps_train.csv
│   │   └── gfs_train.csv
│   ├── test/
│   │   ├── ldaps_test.csv
│   │   └── gfs_test.csv
│   ├── sample_submission.csv
│   └── data_description.md
├── baseline.ipynb               # 메인 실행 노트북
├── baseline_submit.csv          # 최종 산출물
└── README.md                    # 프로젝트 안내 문서
```

---

## 🚀 빠른 시작 (Quick Start)

### 1. 환경 설정 및 필요 패키지 설치
```bash
pip install numpy pandas scikit-learn lightgbm matplotlib
```

### 2. 코드 실행 순서
1. `open.zip` 데이터 파일을 작업 디렉토리에 배치합니다.
2. `baseline.ipynb` 노트북을 열고 다음 단계들을 순서대로 실행합니다:
   - 데이터 로드 및 기상 변수 격자 평균 집계
   - 시간대별 캘린더 피처 생성 및 Feature Matrix 구축
   - 그룹별(`kpx_group_1/2/3`) 결측 제외 후 LGBM/RandomForest 모델 학습
   - 테스트 셋 추론 및 Capacity 기반 클리핑 적용
   - `baseline_submit.csv` 저장

---

## 📈 모델 개선 아이디어 (Next Steps)

- **풍속/풍향 물리 벡터 분해**: 풍속(Speed) 및 풍향(Direction)의 $u, v$ 성분을 이용한 풍속 크기(Magnitude) 및 거듭제곱 피처 생성 (풍력 발전량은 통상 풍속의 세제곱에 비례)
- **격자별 가중치 적용**: 단순 평균 대신 발전소 위치 기준 거리에 따른 Inverse Distance Weighting(IDW) 집계
- **시계열 Lag 피처**: 직전 시점의 예보 변화율 및 롤링 통계량(Rolling Mean/Std) 추가
- **하이퍼파라미터 튜닝**: Optuna 등을 활용한 모델별 최적 파라미터 탐색
