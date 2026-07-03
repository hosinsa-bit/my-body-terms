# my body 약관 사이트

이 저장소는 토스 앱인앱 등록 시 사용할 수 있는 `my body` 정적 약관 사이트입니다. 순수 HTML/CSS만 사용하며 GitHub Pages에서 바로 열 수 있습니다.

## 포함된 페이지

- `index.html`: 앱 소개, 약관 링크 모음, 문의 이메일
- `terms.html`: 서비스 이용약관
- `privacy.html`: 개인정보처리방침
- `marketing.html`: 마케팅 정보 수신 동의
- `support.html`: 고객지원 안내
- `css/style.css`: 공통 스타일

## GitHub 저장소 생성 방법

1. GitHub에 로그인합니다.
2. 오른쪽 위 `+` 버튼을 누르고 `New repository`를 선택합니다.
3. 저장소 이름을 입력합니다. 예: `my-body-terms`
4. 공개 저장소로 운영하려면 `Public`을 선택합니다.
5. `Create repository`를 누릅니다.

## 파일 업로드 방법

### 웹 화면에서 업로드

1. 생성한 GitHub 저장소로 이동합니다.
2. `Add file` > `Upload files`를 선택합니다.
3. 이 폴더의 아래 파일과 폴더를 업로드합니다.
   - `index.html`
   - `terms.html`
   - `privacy.html`
   - `marketing.html`
   - `support.html`
   - `css/style.css`
   - `README.md`
4. 커밋 메시지를 입력합니다. 예: `Add my body terms site`
5. `Commit changes`를 누릅니다.

### Git 명령어로 업로드

```bash
git init
git add index.html terms.html privacy.html marketing.html support.html css/style.css README.md
git commit -m "Add my body terms site"
git branch -M main
git remote add origin https://github.com/사용자명/my-body-terms.git
git push -u origin main
```

## GitHub Pages 배포 방법

1. GitHub 저장소 화면에서 `Settings`로 이동합니다.
2. 왼쪽 메뉴에서 `Pages`를 선택합니다.
3. `Build and deployment` 영역에서 `Source`를 `Deploy from a branch`로 선택합니다.
4. `Branch`를 `main`으로 선택합니다.
5. 폴더는 `/ (root)`를 선택합니다.
6. `Save`를 누릅니다.
7. 잠시 후 같은 화면에 배포 URL이 표시됩니다.

## 배포 후 URL 예시

저장소 이름이 `my-body-terms`라면 URL은 보통 아래와 같습니다.

```text
https://사용자명.github.io/my-body-terms/
```

각 약관 페이지 URL 예시는 다음과 같습니다.

```text
https://사용자명.github.io/my-body-terms/terms.html
https://사용자명.github.io/my-body-terms/privacy.html
https://사용자명.github.io/my-body-terms/marketing.html
https://사용자명.github.io/my-body-terms/support.html
```

## 토스 약관 URL 등록 예시

토스 앱인앱 등록 화면에서 아래처럼 입력할 수 있습니다.

- 서비스 이용약관 URL: `https://사용자명.github.io/my-body-terms/terms.html`
- 개인정보처리방침 URL: `https://사용자명.github.io/my-body-terms/privacy.html`
- 마케팅 정보 수신 동의 URL: `https://사용자명.github.io/my-body-terms/marketing.html`
- 고객지원 URL: `https://사용자명.github.io/my-body-terms/support.html`

## 운영자 TODO

아래 항목은 실제 등록 전에 운영자 정보에 맞게 수정해야 합니다.

- 상호: TODO
- 대표자: TODO
- 사업자등록번호: TODO
- 사업장 주소: TODO
- 개인정보 보호책임자: TODO

문의 이메일은 `bumsh2@gmail.com`으로 기재되어 있습니다.
