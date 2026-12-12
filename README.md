# hacks0921.github.io (도메인 루트 사이트)

안드로이드 Digital Asset Links는 **호스트 루트**에서만 읽습니다.

- 앱(TWA)이 가리키는 주소: `https://hacks0921.github.io/goe-mech-bid-hub/`
- 안드로이드가 확인하는 파일: `https://hacks0921.github.io/.well-known/assetlinks.json`
- 패키지 이름: `io.github.hacks0921.goemechbidhub`

## 파일

- `.well-known/assetlinks.json` — TWA 앱 링크 검증용. `sha256_cert_fingerprints`는 아직
  `REPLACE_WITH_PLAY_CONSOLE_APP_SIGNING_SHA256` 자리표시자입니다.
- `.nojekyll` — GitHub Pages가 Jekyll 처리를 건너뛰게 해 `.well-known` 같은 숨김 폴더를
  그대로 배포합니다. **이 파일을 지우면 assetlinks.json 이 404가 됩니다.**
- `index.html` — 루트 접속 시 허브로 안내하는 간단한 페이지.

## 지문 채우는 순서

1. Play Console에서 앱 게시(내부 테스트 이상) 후 `.aab` 업로드
2. Play Console → 설정 → 앱 무결성 → 앱 서명 키 인증서 → **SHA-256** 복사
3. `.well-known/assetlinks.json` 의 `REPLACE_WITH_PLAY_CONSOLE_APP_SIGNING_SHA256` 을 그 값으로 교체
4. 커밋·푸시 후 확인

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://hacks0921.github.io/.well-known/assetlinks.json
```
