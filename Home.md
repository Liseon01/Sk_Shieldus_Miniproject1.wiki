# 🏨 Hotel Comparison Project

Python 기반의 호텔 비교 시뮬레이션 시스템입니다. Agoda 스타일의 웹 스크래핑을 가정하고, 시뮬레이션 데이터를 생성하여 가격, 평점, 가성비 기준으로 호텔을 추천합니다.

## 주요 기능
- 도시별 호텔 데이터 생성 (시뮬레이션)
- 호텔 정보 분석 및 추천
- CSV / JSON 저장 기능
- 가성비 / 럭셔리 / 예산형 추천 기능

## 사용 기술
- Python 3.9+
- requests
- BeautifulSoup
- json / csv
- random, datetime 등 표준 라이브러리

> 현재는 실제 웹 스크래핑은 구현되어 있지 않으며, `HotelDataSimulator` 클래스를 이용해 무작위로 데이터를 생성합니다.
