# ROME 다운로드

GitHub 회원가입과 로그인 없이 사용할 수 있습니다. 컴퓨터에 맞는 파일 한 개를 받으세요.

| 컴퓨터 | 최신 버전 | 처음 실행할 때 |
| --- | --- | --- |
| Windows 64비트 | **[ROME.exe 다운로드](https://github.com/JVkimJH/ROME-Downloads/releases/download/windows-x64/ROME.exe)** | 전용 폴더에 저장한 후 더블클릭하세요. |
| Mac · Apple Silicon | **[ROME.app.zip 다운로드](https://github.com/JVkimJH/ROME-Downloads/releases/download/macos-arm64/ROME.app.zip)** | 압축을 풀고 ROME.app을 응용 프로그램으로 옮겨 여세요. |

Mac은 Apple Silicon 모델만 지원합니다. Intel Mac은 지원하지 않습니다.

Windows에서 이전 ROME의 설정과 별점을 이어 쓰려면 기존 data 폴더 옆에 ROME.exe를 두세요.

처음 한 번만 새 파일을 받아 주세요. 이후 앱을 열 때 새 버전이 있으면 내려받아 서명을 확인하고 실행합니다. 업데이트를 받을 수 없으면 기존 버전으로 열립니다. GitHub CLI 설치나 터미널 입력은 필요 없습니다.

배포용 인증서 서명 및 Apple 공증 전입니다. 처음 실행할 때 운영체제에서 경고가 표시될 수 있습니다. 다운로드 출처와 파일명을 확인하세요.

릴리스에 함께 있는 update.json은 앱이 자동으로 읽는 파일입니다. 따로 받을 필요가 없습니다.

[LUME와 ROME 전체 다운로드 보기](https://github.com/JVkimJH/LUME-Downloads#readme)

## 📋 패치 내역

### 2026-12-24

**사진 보기**
- 그리드에서 **Ctrl + 휠**(Mac은 **⌘ + 휠**)로 한 줄에 보이는 사진 수를 조절합니다. 최소 2장까지 줄일 수 있고, 바꾼 값은 다음에 열 때도 기억합니다.
- **JPE · JFIF · HEIC · HEIF · AVIF · GIF** 파일의 첫 화면을 볼 수 있습니다. (RAW는 제외)
- 사진 정보에 **촬영자**가 표시됩니다. 항목을 클릭하면 값이 복사되고, **Ctrl/⌘**로 여러 항목을 골라 **Ctrl+C / ⌘C**로 한꺼번에 복사할 수 있습니다.

**별점 · 편집**
- 별점 색상에 **빨강 · 노랑 · 민트**를 추가했고, 고른 색상은 저장됩니다. 새 별점과 해제는 **JPEG · PNG · WebP · 일반 TIFF** 파일에 자동으로 기록되며, 그 밖의 형식은 ROME 안에 보관합니다. 기존의 별점 일괄 저장 버튼은 없어졌습니다.
- 한 장 보기에서 **Alt + 휠**(Mac은 **Option + 휠**)로 수평을 정밀하게 맞춥니다. 빈 모서리는 안쪽으로 잘라 내고 **Enter**로 원본에 적용하며, 이동하거나 **Esc**를 누르면 취소합니다.
- 그리드에서 **V** 키로 선택한 사진을 왼쪽 또는 오른쪽으로 **90°씩 한꺼번에 회전**합니다. 방향을 고르면 원본에 저장하고, 저장하지 못한 파일은 따로 알려 줍니다.

**업데이트 · 지원 환경**
- GitHub 로그인 없이 **서명이 확인된 업데이트만 자동으로** 받습니다.
- Intel Mac 지원을 종료했습니다. Apple Silicon Mac과 Windows 64비트만 지원합니다.
