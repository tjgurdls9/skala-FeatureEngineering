# skala-FeatureEngineering

SKALA Feature Engineering 실습. Titanic 생존 예측 데이터를 대상으로 파생변수 생성부터 변수 선택까지 전 과정을 다룹니다.

## 파일

- `종합실습_결과물_Feature Engineering_서혁인.ipynb` — 종합실습 제출본
- `종합실습_결과물_FeatureEngineering_서혁인/` — 제출 패키지 (노트북 + 결과 xlsx)

## 종합실습 결과

| 항목 | 값 |
|---|---|
| 최종 변수 개수 | 17 |
| Train Accuracy | 0.9936 |
| Test Accuracy | 0.8246 |

Train과 Test 정확도 차이가 큰 편이라 과적합이 남아 있습니다.

### 적용한 처리

**Feature Creation** — Name에서 정규식으로 호칭(`Title`)을 추출해 희귀 호칭을 통합하고, `FamilySize`, `Deck`을 생성. 여기에 실습코드에 없던 파생변수 3개를 추가했습니다.

- `FamilyGroup` : FamilySize를 Alone / Small / Large 3구간으로 구간화
- `NameLength` : 이름 길이 (사회경제적 지위 대리 변수)
- `AgeMissing` : Age 결측 여부 플래그 — 결측 대체 **전에** 생성해 정보를 보존

**Feature Transformation**

- 결측 대체 — `Age`는 Train 기준 (Title × Pclass) 그룹 중앙값, 그 외 연속형은 Train 중앙값, 범주형은 `Unknown` 신규 범주
- 이상치 — IQR(1.5) 탐지 후 Train 기준 경계값으로 Winsorizing (건수 유지)
- 인코딩 — `Deck`의 Train 빈도 20 미만 희귀범주를 `Other`로 묶고 One-Hot (`drop_first=True`)

대체·경계값·빈도 기준을 모두 **Train에서만** 산출해 Test에 적용하는 방식으로 데이터 누수를 막았습니다.

**Feature Selection** — 단일값 변수 제거 → 상관계수 절대값 0.7 이상 중복 변수 제거 → Feature Importance 상위 N개 선택 (변수 개수별 성능 비교 후 17개로 결정)

## 실행

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook
```

수업용 `Feature Engineering.ipynb`와 배포 가이드는 업로드하지 않습니다. 직접 작성한 종합실습 제출 결과만 포함합니다.
