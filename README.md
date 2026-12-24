# 맛집 탐방 기록

개인용 맛집 기록 웹앱입니다. GitHub Pages로 열립니다: https://appleorchard78.github.io/matjip/

- 다녀온 곳·가고 싶은 곳 기록 (메뉴, 금액, 별점, 후기, 사진)
- 구글 지도에 핀 표시, 주소로 위치 자동 찾기 (해외 포함)
- 이 근처 가고 싶은 곳 찾기, 사진 모아보기
- 기록과 사진은 **본인 Google Drive의 ‘맛집 탐방 기록’ 폴더**에 저장 (Google 로그인 필요)

## 설정값

`index.html` 맨 위 `CFG`에 Google Cloud에서 발급한 값이 들어 있습니다.

- `apiKey`: Maps JavaScript API, Geocoding API용 키. Google Cloud에서 `https://appleorchard78.github.io/*`에서만 쓰이도록 제한해 둠
- `clientId`: Google 로그인(OAuth)용 클라이언트 ID. 승인된 원본은 `https://appleorchard78.github.io`
- `mapId`: 지도 스타일 ID (`DEMO_MAP_ID`는 시험용 기본값)

이 값들은 브라우저에서 동작하는 공개 값입니다. 클라이언트 보안 비밀번호(client secret)는 이 저장소에 넣지 않습니다.

## 데이터 형식

저장할 때마다 `맛집기록_YYYYMMDD-HHMMSS.json` 파일을 새로 만들고, 최근 10개만 남깁니다. Claude 안의 ‘맛집 탐방 기록’ 아티팩트와 같은 폴더·형식을 써서 서로 기록을 공유합니다.

지도·주소 자료: Google Maps Platform
