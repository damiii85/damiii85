<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:B74673,55:E77FA7,100:F8BED4&amp;height=130&amp;section=header" alt="로즈 핑크 물결 배너" />
  <img src="https://readme-typing-svg.demolab.com?font=DM+Sans&amp;weight=600&amp;size=27&amp;duration=2800&amp;pause=1100&amp;color=C34F80&amp;center=true&amp;vCenter=true&amp;width=430&amp;lines=Hi%2C+I%27m+Yedam" alt="Hi, I'm Yedam" />
  <img src="https://img.shields.io/badge/Python-A94369?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python" />
</div>

## 대표 프로젝트

### SPOT CHECK · 창업 후보지 비교와 답사

예비 창업자가 “성심당 근처에서 카페를 열고 싶다”고 입력하면, 주변 카페 수와 역까지의 거리를 살펴보고 답사할 곳을 기록할 수 있습니다. 저는 **조건 입력 → 후보 비교 → 답사 보고서**로 이어지는 흐름을 기획했습니다. 지역 평균 임대료만으로는 개별 매물의 월세를 알 수 없어, 실제 월세를 확인할 때까지 예산 충족 여부를 보류하도록 했습니다.

[![성심당 주변 카페와 중앙로역을 보여주는 SPOT CHECK 분석 화면](https://raw.githubusercontent.com/damiii85/SPOT_CHECK/main/outputs/5.%20검증%20결과/03-추천-지도와-후보.png)](https://github.com/damiii85/SPOT_CHECK)

*분석 당시 성심당 본점 반경 200m 안에는 카페 39곳이 있었고, 중앙로역까지의 직선거리는 약 163m였습니다.*

[프로젝트](https://github.com/damiii85/SPOT_CHECK) · [요구사항 정의서](https://github.com/damiii85/SPOT_CHECK/blob/main/outputs/1.%20요구사항_정의서.md) · [답사 보고서 화면](https://github.com/damiii85/SPOT_CHECK/blob/main/outputs/5.%20검증%20결과/05-답사-보고서-작성.png)

| 프로젝트 | 기획과 결과물 |
| --- | --- |
| [오솜도솜 · SOM HUNTERS](https://github.com/damiii85/project/tree/main/everlandproject) | 에버랜드 방문객이 파크를 탐험하며 멤버십 포인트 ‘솜’을 모으는 경험을 기획했습니다. 결제할 때 외에도 앱을 열 이유를 지도 프로토타입으로 제안해 공모전 본선에 진출했습니다. |
| [SPORT MATCH](https://github.com/damiii85/project/tree/main/SPORT_MATCH) | 종목·요일·시간대·예산으로 공공 스포츠 강좌를 비교하는 MVP입니다. 달마다 반복되는 같은 강좌의 기록을 최신 수강월 기준으로 묶어 원하는 수업을 찾기 쉽게 했습니다. |

## Python으로 다룬 문제

- **상권 분석** · ‘500m 이내’처럼 입력한 거리를 미터로 통일하고, 좌표 간 거리로 점포를 골라 집계합니다. [반경 처리 코드](https://github.com/damiii85/ssafy/blob/main/aiproject2/src/services/distance_scope.py)
- **텍스트 전처리** · Django 댓글 분석 프로젝트에서 수집한 문장의 이모티콘과 특수문자를 정리하고, 길이 기준을 적용해 분석에 사용할 댓글을 선별합니다. [댓글 전처리 코드](https://github.com/damiii85/ssafy/blob/main/05-pjt/crawling/services/clean.py)



<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/damiii85/damiii85/output/snake-dark.svg" />
    <img width="96%" src="https://raw.githubusercontent.com/damiii85/damiii85/output/snake.svg" alt="damiii85 GitHub 기여 내역 스네이크 애니메이션" />
  </picture>
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:B74673,55:E77FA7,100:F8BED4&amp;height=80&amp;section=footer" alt="" />
</div>
