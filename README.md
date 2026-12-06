# 유작 일일호프 메뉴 사이트

## 구성
- `public/index.html`: QR로 연결할 메뉴판 첫 화면
- `public/songs.html`: 특별 메뉴의 링크로 연결되는 노래 신청 목록

## 노래 추가하기
`public/songs.html`에서 기존 `<div class="song">...</div>` 블록을 복사해 목록 안에 추가하고,
번호/신청자/곡명을 바꾸면 됩니다.

## Render 배포
1. 압축을 풀고 GitHub 새 저장소에 `public` 폴더를 포함해 업로드합니다.
2. Render에서 **New + → Static Site**를 선택하고 GitHub 저장소를 연결합니다.
3. Build Command는 비워두고, Publish Directory에 `public`을 입력해 배포합니다.
4. 배포가 끝나면 Render가 제공한 `https://....onrender.com` 주소가 메뉴판 주소입니다.
5. 그 주소를 QR 코드로 만들면 됩니다. QR은 `https://....onrender.com/`를 가리키게 하세요.

변경사항을 GitHub에 push하면 Render가 자동으로 다시 배포합니다.
