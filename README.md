# 컴퓨터비전 포트폴리오 데모 영상

포트폴리오 PDF에 넣지 못한 영상을 모았습니다. **[영상 재생 페이지](https://black940514.github.io/cv-portfolio-demos/)** 에서 바로 볼 수 있습니다. 아래 미리보기를 눌러도 같은 페이지로 이동합니다.

| 포트폴리오 | 내용 | 전체 영상 |
|---|---|---|
| 01 객체 탐지 | 야외 오탐 대응: 합성 데이터 학습 전·후 | [학습 전](https://black940514.github.io/cv-portfolio-demos/#detection) · [학습 후](https://black940514.github.io/cv-portfolio-demos/#detection) (각 10초) |
| 02 차량 추적 | 추적 설정 비교 | [영상](https://black940514.github.io/cv-portfolio-demos/#tracking) (36초) |
| 04 카메라 보정 | 차선–지도 정합 자동 보정 과정 | [영상](https://black940514.github.io/cv-portfolio-demos/#calibration) (41초) |
| 05 개인 프로젝트 | 태반 혈관 지도 생성 | [영상](https://black940514.github.io/cv-portfolio-demos/#vessel) (42초) |

## 01. 객체 탐지: 야외 오탐 대응

고라니를 사람으로 검출하는 오탐이 있었지만 학습에 쓸 고라니 사진이 부족했습니다. 도로 사진에 고라니를 합성한 학습 데이터(약 2,000장)를 만들어 다시 학습했습니다.

| 학습 전: 고라니를 사람으로 검출 | 학습 후: 검출하지 않음 |
|---|---|
| [![학습 전](previews/detection_before.gif)](https://black940514.github.io/cv-portfolio-demos/#detection) | [![학습 후](previews/detection_after.gif)](https://black940514.github.io/cv-portfolio-demos/#detection) |

- 같은 10초 장면(323프레임)에서 오검출 프레임이 259장에서 25장으로 줄었습니다.
- 이 장면 하나의 결과이며, 전체 환경의 오탐률을 뜻하지 않습니다.
- 모델: RT-DETRv2. 탐지 모델 학습과 학습 파이프라인 구축을 맡았습니다.

## 02. 차량 추적: ID shift 감소

차량이 겹치거나 멀리 있으면 추적 ID가 옆 차량으로 옮겨 붙어, 궤적이 반대로 잡히고 역주행으로 잘못 판단하는 문제가 있었습니다. 공개 추적 모델 8종을 같은 기준으로 비교하고 설정을 조정했습니다.

[![차량 추적 비교](previews/tracking_comparison.gif)](https://black940514.github.io/cv-portfolio-demos/#tracking)

- 화면 왼쪽(Production)이 기존 설정, 오른쪽(Baseline, round-2 settings)이 바꾼 설정입니다.
- 평가 영상 전체에서 ID shift가 기존 대비 14% 줄었습니다.
- 40프레임 이상 이어진 차량 886대 중 한 차량이 같은 ID로 추적되는 비율이 91.0%에서 92.8%로 올랐습니다.
- 영상은 그 가운데 일부 구간을 발췌한 것입니다.
- 기술: RT-DETRv2, ByteTrack, boxmot, TrackEval

## 04. 카메라 위치·방향 자동 보정

영상 속 차량 위치를 지도 좌표로 옮기려면 카메라마다 위치·방향 보정이 필요합니다. 영상에서 분할한 차선과 지도 차선의 거리(chamfer distance)가 최소가 되는 자세를 CMA-ES로 탐색합니다.

[![카메라 자동 보정](previews/camera_calibration.gif)](https://black940514.github.io/cv-portfolio-demos/#calibration)

- 순서: 차선 분할 → 시작 방향 추정 → 위치·방향 함께 탐색 → 최적 자세
- 카메라 한 대당 사전 작업 시간이 약 70% 줄었습니다(작업자 추정). 영상 길이는 실제 처리 시간과 다릅니다.
- 기술: DINOv3 세그멘테이션, CMA-ES, chamfer distance 정합

## 05. 개인 프로젝트: 태반 혈관 지도 생성

태아경 수술 화면에는 태반 혈관의 일부만 보입니다. 화면마다 혈관을 분할하고(segmentation), 특징점 매칭으로 이웃 화면을 정합한 뒤(registration), 한 장의 혈관 지도로 이었습니다(mosaicking).

아래 영상에는 수술 내시경 화면이 나옵니다.

[![혈관 지도 생성](previews/vessel_map_demo.gif)](https://black940514.github.io/cv-portfolio-demos/#vessel)

- 미리 계산한 결과를 재생한 것이며 실시간 시연이 아닙니다.
- 혈관 분할 IoU 0.78(병원 4곳, 수술 영상 18개)은 분할 성능이며, 완성된 지도의 정합 정확도를 뜻하지 않습니다.
- 기술: PyTorch, timm, U-Net, DINOv2, LoFTR

**출처와 라이선스 (이 영상과 미리보기에만 적용)**

- 원본 영상: FetReg (Bano 외), UCL, https://doi.org/10.5522/04/30417166.v1
- 원본 프레임에 예측 마스크, 정합 결과, 자막을 더하고 일부 구간을 발췌했습니다.
- `videos/vessel_map_demo.mp4`와 `previews/vessel_map_demo.gif`는 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)을 따릅니다.
- 모델 학습·평가에는 TTTSNet (Płotka 외, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), https://doi.org/10.5281/zenodo.16309259)도 사용했습니다.

## 안내

이 저장소의 다른 영상은 포트폴리오 열람용이며, 재배포나 다른 용도의 사용은 허용하지 않습니다.
