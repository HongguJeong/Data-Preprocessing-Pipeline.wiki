**m1w2 데이터 세트 구축 방법**

- label-studio Upload 후 수작업 레이블링

- 작업
  - worker 클래스 추가

- 레이블링 과정
  1. SHWD 데이터 세트 다운로드
  2. yolov5x(pretrained)를 이용하여 person 클래스만 .txt 파일로 추출
  3. SHWD 데이터 세트 포맷 변환(VOC to yolo)
  4. merge
  5. label-studio Upload 후 클래스 검수

- 진행 정도
  - validation 세트(약 1500 여장) 에 대해 검수 완료
  - train 세트에 대해 검수 진행 X

- 결과물
  - m1w2 