# ⚽ 선수 클러스터링 기반 팀 스타일 비교 및 이적 추천 시스템

> **YSAL 8기 축구팀 1차 프로젝트 (2026.04)**  
> FIFA 23 세부 능력치 데이터를 바탕으로 선수의 플레이 스타일을 포지션별 역할 군집으로 분류하고, 팀 전술 유사도 및 이적 추천 점수를 산출하는 데이터 기반 스카우팅 프로젝트입니다.

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Preprocessing-150458?style=flat&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-PCA%20%7C%20GMM-F7931E?style=flat&logo=scikitlearn&logoColor=white)

---

## 📌 1. 프로젝트 개요 및 배경
* **문제 의식:** 성공적인 영입은 선수의 절대적 기량(Overall)뿐만 아니라 **팀의 전술적 구조 및 기존 선수 조합과의 시너지**에 달려 있습니다.
* **접근 방식:** 선수를 단순 포지션이 아닌 **세부 역할(Role) 유형**으로 군집화한 뒤, 팀별 로스터의 군집 분포를 벡터화하여 전술 유사도를 측정하고 맞춤형 이적 후보를 추천합니다.
* **데이터 출처:** Kaggle FIFA 23 Player Dataset (2022/23 시즌 유럽 5대 리그 상위 5개 팀, 총 25개 팀)

---

## 👨‍💻 2. 담당 역할 (My Contribution)
본 팀 프로젝트에서 **데이터 파이프라인 구축, 피처 엔지니어링, 정규화 및 차원 축소(PCA)** 파트를 전담했습니다.

### ① 데이터셋 구성 및 포지션 그룹화 (`data/raw/top5_leagues_22_23_top5_teams.csv`)
* **표본 필터링:** 유럽 5대 리그 상위 5팀 소속, Overall 70 이상 필드 플레이어 **총 647명** 선별 (골키퍼 제외)
* **포지션 재분류:** 세분화된 원본 포지션을 전술적 역할 단위의 4개 그룹으로 통합
  * `FW` (223명) / `MF` (164명) / `CB` (147명) / `FB` (113명)

### ② 피처 선정 및 개인별 능력치 분배 정규화 (`data/processed/row_normalized_player_data.csv`)
* **피처 선정:** 골키퍼 관련 변수 및 문자형 범주를 제외하고, 선수의 플레이 성향을 직접 반영하는 **29개 세부 능력치** 선정 (`attacking_*`, `skill_*`, `movement_*`, `power_*`, `mentality_*`, `defending_*`)
* **트러블슈팅 & 핵심 설계 (Row-wise Normalization):**
  * **문제:** 원본 능력치 그대로 클러스터링할 경우, 플레이 스타일이 아니라 **'잘하는 선수(높은 Overall) vs 못하는 선수'**로 군집이 나뉘는 문제가 발생합니다.
  * **해결:** 각 선수의 세부 능력치를 **선수 개인의 능력치 총합으로 나누는 행(Row) 단위 정규화**를 적용해 모든 선수의 능력치 합을 `1.0`으로 통일했습니다. 이를 통해 기량 차이를 통제하고 순수한 **능력치 배분 비율(플레이 스타일)**만 추출했습니다.

### ③ 포지션별 독립 PCA 수행 (`data/processed/final_pca_features_by_position.csv`)
* 전체 선수에게 일괄 차원 축소를 적용하면 포지션 간 차이(예: 공격수 vs 수비수)만 부각되는 한계가 있습니다.
* 이를 해결하기 위해 `FW`, `MF`, `CB`, `FB` **각 포지션 그룹별로 독립적인 PCA를 수행하여 5개의 주성분(`PC1`~`PC5`)**을 추출, 동일 포지션 내 세부 역할 차이를 극대화했습니다.

---

## 📊 3. 전체 분석 파이프라인 및 주요 결과

### ① 포지션별 GMM 클러스터링 (12개 세부 역할 도출)
* K-means와 GMM의 실루엣 스코어를 비교하여, 선수의 복합적 플레이 스타일을 확률적으로 반영할 수 있는 **GMM (k=3)** 최종 채택
* **도출된 역할 군집 예시:**
  * **FW:** 피지컬 스트라이커 / 창의적 플레이메이커 / 테크니컬 윙어
  * **MF:** 어시스트형 플레이메이커 / 박스투박스 미드필더 / 수비형 미드필더
  * **CB:** 애슬레틱 CB / 전통 수비형 CB / 빌드업형 CB
  * **FB:** 피지컬 FB / 공격형 FB / 공수겸용 FB

<!-- ![PCA & GMM 결과](assets/pca_gmm_clusters.png) -->

### ② 팀 스타일 벡터화 및 코사인 유사도 비교
* 12개 역할 군집별 선수 빈도수로 각 팀의 **12차원 프로필 벡터**를 구축하고, 25개 팀 간 코사인 유사도 산출 (범위: `0.55 ~ 0.99`)
* **최고 유사도 쌍:** Real Madrid – PSG (`0.990`), Arsenal – Villarreal (`0.967`)
* **최저 유사도 쌍:** Borussia Dortmund – Lazio (`0.552`), Real Sociedad – FC Barcelona (`0.590`)

<!-- ![팀 유사도 히트맵](assets/team_similarity_heatmap.png) -->

### ③ 이적 추천 시스템
* 타겟 팀의 클러스터 분포를 바탕으로 **주력 유형 강화** 및 **부족 유형 보완** 전략 수립
* 복합 추천 점수 산출:
  $$\text{Total Score} = 0.35 \times \text{Team Similarity} + 0.30 \times \text{Overall}_{\text{norm}} + 0.20 \times \text{Value Score}_{\text{norm}} + 0.15 \times \text{Age Score}$$
* **현실 정합성 확인:** Arsenal(플레이메이커·박스투박스·섀도우 스트라이커 부족) 및 Villarreal의 취약 유형 진단 결과가 이후 실제 이적시장 영입(데클란 라이스, 카이 하베르츠, 위리엔 팀버르 등)과 높은 일치도를 보임

<!-- ![이적 추천 결과](assets/transfer_recommendation_grid.png) -->

---

## ⚠️ 4. 한계점 및 향후 발전 방향
* **한계점:** 단일 시즌(22/23) 정적 능력치 데이터 사용으로 인해 실루엣 점수가 다소 낮고(0.15~0.26), 실제 경기 내 전술적 움직임 반영에 한계가 존재함
* **향후 방향:** 다중 시즌 데이터 확장, 경기 이벤트 데이터 결합, GNN(Graph Neural Network)을 활용한 선수 간 시너지 모델링

---

## 📂 5. 산출물
* [📄 최종 발표 자료 (PDF)](docs/Project_1_축구팀.pdf)
