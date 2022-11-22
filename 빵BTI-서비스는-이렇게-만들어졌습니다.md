# 빵BTI 서비스 기획의도
**✅ 개인별로 좋아하는 빵의 선호도가 다르고 입맛에 따라 특정 종류의 빵만 먹는 상황을 발견**
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-1](https://user-images.githubusercontent.com/109575863/203263482-f30ef791-b416-4984-b085-b8b88c19732d.jpeg)
<br>

**✅ 선물용 빵 구입, 식사 후 디저트 맛집, 빵지 순례 등 빵집을 방문하는 다양한 맥락을 발견**
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-2](https://user-images.githubusercontent.com/109575863/203263578-ed63ee79-fda9-4056-a0cc-3736caed5343.jpeg)
<br>

**✅ 현재의 미식 앱 및 리뷰 앱은 개인의 입맛과 빵집 방문 맥락에 맞는 빵집을 찾기가 어려움 ▶️ 내 입맛과 상황에 맞는 빵 맛집을 쉽게 찾는 방법은?**
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-3](https://user-images.githubusercontent.com/109575863/203263595-c3cdb0e0-d967-4614-aed9-6bfbbf81340c.jpeg)
<br>

**✅ MBTI 유형 테스트 방식을 차용하여 쉽고, 재미있고, 편하게 개인의 입맛과 성향에 맞는 빵집 추천 리스트를 받을 수 있도록 서비스 기획**
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-6](https://user-images.githubusercontent.com/109575863/203264550-20343a3e-71b8-4747-bcdd-e04f2a670e5e.jpeg)

<br>

# 빵 종류 데이터 수집
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-9](https://user-images.githubusercontent.com/109575863/203264870-3b4a43e8-2ed1-446e-9164-d29dfd7539c6.jpeg)
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-10](https://user-images.githubusercontent.com/109575863/203264915-0e48f597-9386-480b-bd7f-339d405a1a47.jpeg)
### 트렌디하고 수요가 높을 것으로 예상되는 18 종류의 빵 선정
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-11](https://user-images.githubusercontent.com/109575863/203265096-5f9a09db-2d55-41ea-a5ea-3d8073b3d732.jpeg)

<br>

# 빵집 리뷰 데이터 수집
### '서울 000 맛집'(e.g. 서울 까눌레 맛집)으로 검색하여 네이버 플레이스 영수증 리뷰 500개 이상인 인기 맛집만을 선별
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-13](https://user-images.githubusercontent.com/109575863/203265370-394802fe-5faa-445c-ad2a-b65a635a1116.jpeg)

<br>

# 데이터 분석 - 텍스트 분석 및 군집 분석
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-14](https://user-images.githubusercontent.com/109575863/203265529-ebf5b885-f313-4976-9df6-e963840003d1.jpeg)
## 빵 특성에 따른 그룹핑
### 파이썬 kiwi 형태소 분석기를 활용해 텍스트분석
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-17](https://user-images.githubusercontent.com/109575863/203265646-a3daf3a1-e882-4af9-9714-f6a476546681.jpeg)
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-19](https://user-images.githubusercontent.com/109575863/203265680-9bfad40b-6d98-4a4d-8c2d-b6165866cae9.jpeg)
### 계층군집화 - 완전연결방법으로 빵 종류 클러스터링
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-20](https://user-images.githubusercontent.com/109575863/203265707-5824d3b2-b582-4975-b6cf-4c98748d112a.jpeg)

<br>

## 빵집 특성에 따른 그룹핑
### 파이썬 KoNLPy 형태소 분석기를 활용해 텍스트분석
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-25](https://user-images.githubusercontent.com/109575863/203266276-20c7af27-6102-472e-a7e9-0cb2e7a4ea79.jpeg)
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-30](https://user-images.githubusercontent.com/109575863/203266333-5f33d5ed-8e86-4ff5-a532-35d7d42c2336.jpeg)

<br>

# 서비스 제작
## 서비스 사용 플로우
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-31](https://user-images.githubusercontent.com/109575863/203266381-dfd8ca82-b4fc-41c6-b932-4c3572d3b6e5.jpeg)

## 유형 테스트 로직 기획
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-32](https://user-images.githubusercontent.com/109575863/203266539-72dae7bd-f7cc-4b7d-9d19-4b9ecc26b6c8.jpeg)
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-33](https://user-images.githubusercontent.com/109575863/203266569-28ab926a-8bb8-4232-9378-5cd2cad7f28f.jpeg)
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-34](https://user-images.githubusercontent.com/109575863/203266592-30fcd292-7f6f-48e5-ab97-eb15dae324f9.jpeg)
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-35](https://user-images.githubusercontent.com/109575863/203266628-368365f7-c9c2-49c3-baf7-6aa1979be426.jpeg)
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-36](https://user-images.githubusercontent.com/109575863/203266663-1bcc44a3-491a-441c-a21e-645e04860d16.jpeg)
![65b45c87c3a848b7e91a64e9029a6091LqSeid3od7AR96Zt-37](https://user-images.githubusercontent.com/109575863/203266684-8d60e55b-0a5d-404b-8bb9-4b867dc2c3f9.jpeg)

## 빵BTI 유형 테스트 구현
[빵BTI 유형 테스트 링크](https://bbangbti.waveon.io )
<br>
[빵BTI 추천 빵집 리스트 링크](https://www.notion.so/bbang-bti/BTI-cb2cbda48b004f1f9004517f07086e9d)
