# 📌 1. 데이터 수집
- 데이터 소스별 수집 절차, API 활용 방법, 크롤링 예제 코드를 정리

## 1-1. Spotify

### 1-1-1. 관련 링크
- Spotify Web API : https://developer.spotify.com/documentation/web-api
- Spotify Create App : https://developer.spotify.com/documentation/web-api/concepts/apps
- Spotify Get Track's Audio Features : https://developer.spotify.com/documentation/web-api/reference/get-audio-features
- Spotify Docs : https://spotipy.readthedocs.io/en/2.22.1/#
- API 사용법
  - [https://velog.io/@jeo0534/Spotify-API](https://velog.io/@jeo0534/Spotify-API-%EB%8B%A4%EB%A3%A8%EA%B8%B0)
  - [https://velog.io/@eunsuh/K-Pop](https://velog.io/@eunsuh/K-Pop-%EC%98%A4%EB%94%94%EC%98%A4-%ED%8A%B9%EC%84%B1-%EB%B6%84%EC%84%9D-%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EB%B0%B0%EA%B2%BD-Spotify-API%EC%99%80-K-Pop#3-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A0%95%EC%A0%9C)
  - https://conansjh20.tistory.com/54

### 1-1-2. 예제
- 스포티파이 개발자 페이지 로그인 or 회원가입
- [개발자 페이지 대시보드](https://developer.spotify.com/dashboard) > `Create app`
- 생성한 App 에서 `Client ID`, `Client secret` 확인
- Python 애서 아래 코드 실행
``` python
# spotify module 설치
# pip install spotipy

# 스포티파이
import spotipy
from spotipy.oauth2 import SpotifyOAuth
from spotipy.oauth2 import SpotifyClientCredentials

# 구조가 복잡한 JSON 데이터를 디버깅 용도로 출력
import pprint

cid = '351cdecc0fc64af688c07ff4465dc751'
secret = 'fcc03015dcad43e498bbf7c3c69b7b8d'

# 1. SpotifyOAuth 사용 시
# redirect_uri = 'https://localhost:8080'
# sp = spotipy.Spotify(auth_manager=SpotifyOAuth(client_id=cid, client_secret=secret, redirect_uri=redirect_uri))

# 2. SpotifyClientCredentials
client_credentials_manager = SpotifyClientCredentials(client_id = cid, client_secret = secret)
sp = spotipy.Spotify(client_credentials_manager=client_credentials_manager)

result = sp.search('iu',limit=2,type = 'artist')
pprint.pprint(result)
```