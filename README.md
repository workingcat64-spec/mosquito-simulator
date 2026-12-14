# 모기 탐구 비행

3층 건물을 날아다니며 모기의 먹이, 한살이, 생활 속 모기 예방법을 배우는 한국어 3인칭 WebGL 게임입니다.

## 실행

저장소를 내려받아 압축을 풀고 PC 브라우저에서 index.html을 엽니다. 별도 설치나 빌드가 필요 없습니다.

모기를 선택하고 각 층의 빨간 표식을 따라가세요. 타겟의 상체에 접근해 물고 생태 퀴즈를 풀면 해당 층을 완료합니다. 노란 순찰자를 피하고 민트색 통로를 통해 층을 옮기세요.

| 조작 | 키 |
| --- | --- |
| 이동 | WASD |
| 시점 | 마우스 또는 방향키 |
| 상승 / 하강 | Space / Shift |
| 물기 | 클릭 또는 E 유지 |
| 모기 표시 6배 확대 / 복귀 | V |
| 일시정지 | P |

## 학습 자료

실제 모기 10종을 단순화해 표현했습니다. 이동 키를 놓으면 종에 따라 0.42~1.25초 동안 감속합니다. 속도와 감속 시간, 물기 시간은 게임용 수치입니다. 몸길이는 [ECDC 자료](https://www.ecdc.europa.eu/sites/default/files/documents/Reverse-identification-key-for-invasive-mosquito-species.pdf)의 3~6mm 범위에서 공통으로 4.5mm를 적용했습니다. 그림 도감과 퀴즈는 미국 CDC의 [모기 생태](https://www.cdc.gov/mosquitoes/about/), [숲모기의 한살이](https://www.cdc.gov/mosquitoes/about/life-cycle-of-aedes-mosquitoes.html), [집 주변 모기 예방](https://www.cdc.gov/mosquitoes/mosquito-control/mosquito-control-at-home.html) 자료를 참고했습니다.


## 병원체 도감

선택한 모기와 관련된 병원체가 도감에 강조됩니다. 타겟을 물면 가상의 감염 결과가 퀴즈와 비행 기록에 표시됩니다. 병원체 보유 여부와 감염 결과는 교육용 무작위 사례로 실제 감염률이나 진단을 나타내지 않습니다. 감염되더라도 반드시 증상이 생기는 것은 아닙니다.

- [CDC의 뎅기·지카·치쿤구니야 매개 모기 자료](https://www.cdc.gov/dengue/transmission/index.html)
- [CDC의 웨스트나일 바이러스 자료](https://www.cdc.gov/west-nile-virus/php/surveillance-and-control-guidelines/index.html)
- [CDC의 일본뇌염 자료](https://www.cdc.gov/japanese-encephalitis/causes-and-spread/index.html)
- [WHO의 말라리아 자료](https://www.who.int/news-room/questions-and-answers/item/malaria) 및 [매개종 자료](https://cdn.who.int/media/docs/default-source/malaria/vector-control/strategy-document-v5.1.pdf)
