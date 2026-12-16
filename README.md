# Ophthalmology Visual Reference

안과 해부학·시야·굴절·백내장 및 인공수정체를 이해하기 위한 한국어 인터랙티브 학습 자료입니다.

**[전체 자료 열기](https://agathayi.github.io/Ophthalmology-Visual-Reference/)**

## 학습 메뉴

| 페이지 | 주요 기능 |
| --- | --- |
| [눈의 구조](https://agathayi.github.io/Ophthalmology-Visual-Reference/anatomy/) | 해부학적 안구 단면 이미지, 주요 구조와 기능, 빛 경로 |
| [시야 · 굴절 · 시력](https://agathayi.github.io/Ophthalmology-Visual-Reference/visual-field/) | 양안 시야와 반망막 대응, 정시·근시·원시·난시 초점 비교, 시력 및 약시 |
| [백내장 · 인공수정체](https://agathayi.github.io/Ophthalmology-Visual-Reference/cataract/) | 양안 계산기, 수정체 혼탁 1~5단계, 시축·동공축, 렌즈 체험 및 검사 학습 |

## 백내장 계산기

OD와 OS를 한 화면에 입력하고 **결과 보기**를 선택합니다. 확인한 값만 입력하며 한쪽 눈 또는 일부 값이 비어 있어도 확인 가능한 결과는 출력합니다.

- ARK D1·D2 → 각막 주경선 굴절력 차이 `|D2 − D1|` (D)
- TK 난시량, TOPO Astig 및 규칙성 → 난시 교정 방향의 교육용 분기
- Pupil X·Y (μm) → 좌표 합성거리 `sqrt(x² + y²) / 1000` (mm)
- ECC, 굴절교정술 이력, OCT-M/G 소견 → 각막 회복 및 시기능 관련 상담 참고
- 선택 입력: 생활패턴 및 목표 굴절
- 단초점, 향상 단초점, 비회절 EDOF, 회절형 삼중초점 → 교육용 설명 우선도 및 이유, 양안 상담 요약

렌즈를 미리 선택할 필요가 없습니다. 설명 우선도는 임상적으로 검증된 적합도·성공률·합병증 확률이 아닌 **규칙 기반 교육용 점수**이며 합계가 100%일 필요가 없습니다. 핵심 입력이 부족하면 점수를 보류합니다.

## 시각 자료 해석

- 해부학적 안구 단면은 기존 눈 구조 페이지의 래스터 이미지를 재사용합니다. 광선·혼탁 등은 설명을 위한 오버레이입니다.
- 혼탁 1~5단계는 위치·밀도·범위의 시각적 차이를 강조한 예시이며 LOCS III 등 임상 등급과 일대일 대응하지 않습니다.
- 물체 거리, 조절 및 고정 IOL의 초점 이동은 정량적 광선추적이 아닌 개념 모형입니다. 망막 뒤 점선은 가상의 연장선입니다.
- 시야·반망막의 색 영역은 위치 관계를 나타낸 도식이지 환자가 실제로 느끼는 시야결손 모양이 아닙니다.
- Pupil 좌표의 합성거리는 장비 기준점에 대한 거리이며, 실제 IOL 편위 또는 angle kappa 자체가 아닙니다.
- TK는 각막 전면 및 후면을 반영하는 total keratometry이며 수정체 굴절력을 포함하지 않습니다.

## 공개 참고자료

- [ESCRS Recommendations for Cataract Surgery](https://www.escrs.org/escrs-recommendations-for-cataract-surgery)
- [ZEISS IOLMaster 700 — Total Keratometry](https://www.zeiss.com/meditec/en/products/optical-biometers/iolmaster-700.html)
- [Review of angle kappa and multifocal IOL outcomes](https://pmc.ncbi.nlm.nih.gov/articles/PMC12888945/)
- [AAO Cataract in the Adult Eye Preferred Practice Pattern](https://www.aaojournal.org/article/S0161-6420%2821%2900750-8/abstract)
- [Patient perception of visual field loss in glaucoma](https://pubmed.ncbi.nlm.nih.gov/23415421/)

## 사용 범위 및 실행

개인 독학과 교육을 위한 정적 HTML/CSS/JavaScript 사이트입니다. GitHub Pages에서 별도 설치 없이 열 수 있습니다. 입력값을 서버에 전송하는 기능은 없으며, 환자를 식별할 수 있는 정보를 입력하지 마세요. 실제 IOL 모델 및 도수 선택, 수술 가능 여부와 환자별 시력예후 판정에는 사용할 수 없습니다.

