# remotePCR Streamer (Sunshine 포크)

## 목적
원격 PC 대여 서비스 remotePCR의 사업자 PC용 스트리밍 서버. [Sunshine](https://github.com/LizardByte/Sunshine)을 포크해 이름·기본값만 사업자 PC 환경에 맞춘다. 설치·서비스 등록·방화벽은 이 저장소가 아니라 remotePCR 설치기가 한다.

## 포크에는 사업 로직을 넣지 않는다
요금, 결제, 세션 관리, 사업자 정보 등 사업 로직은 이 저장소에 넣지 않는다. 이 포크는 스트리밍 서버 변경만 담고, 사업 로직은 remotePCR 본 저장소에서 다룬다. 포크 diff를 작게 유지해야 upstream 반영이 쉽다.

## 브랜치 규칙
- `upstream`: Sunshine 태그 그대로(현재 `v2026.914.233613`). 우리 변경을 넣지 않는다.
- `main`: `upstream` 위에 우리 변경을 쌓는 브랜치. 릴리스는 여기서 만든다.

## 원래 프로젝트 새 버전 반영 순서
1. `git remote add upstream-src https://github.com/LizardByte/Sunshine.git` (최초 1회) 후 `git fetch upstream-src --tags`
2. `upstream` 브랜치를 새 태그로 옮긴다: `git checkout upstream && git reset --hard vX.Y.Z && git submodule update --init --recursive && git push -f origin upstream`
3. `main`의 작은 관심사별 커밋을 새 태그 위로 리베이스한다: `git checkout main && git rebase upstream` (충돌은 우리 변경 쪽을 기준으로 정리, 푸시는 `--force-with-lease`)
4. upstream `ci-windows.yml`이 바뀌었으면(의존 패키지, 빌드 옵션, 액션 SHA) `remotepcr-release.yml`에 반영한다.
5. 수동 실행(`workflow_dispatch`)으로 CI 빌드를 확인하고, 설치·실행을 손으로 점검한다.
6. 통과하면 새 릴리스 태그를 건다.

`upstream` 브랜치에는 upstream의 워크플로가 그대로 들어 있다. 이들은 `master` 푸시·PR·릴리스 이벤트에만 돌아서 `upstream` 브랜치를 푸시해도 돌지 않는다. `main`에서는 upstream 워크플로와 `dependabot.yml`을 지웠다. Actions 탭에 upstream 워크플로가 보이면 `gh workflow disable <이름>`으로 끈다.

## 버전 규칙
- 태그: `v<upstream 버전>-rpcr.<N>` (예: `v2026.914.233613-rpcr.1`). upstream 버전이 같으면 N만 올린다.
- 릴리스 파일: `remotePCR-Streamer-<태그에서 v를 뺀 값>-x64.zip` 하나. SHA-256은 릴리스 본문에 적는다. MSI·NSIS 설치본은 만들지 않는다.
- zip 루트에 `remotepcr-version.txt`(버전 + CRLF)가 들어간다.
- 빌드 버전(`BUILD_VERSION`)도 같은 값이라 Sunshine 로그·`--version`에 rpcr 버전이 찍힌다.
- 수동 실행 빌드의 버전은 `0.0.0-dev.<실행 번호>`이며 산출물(artifact)로만 남는다.

## 빌드·zip 구성
- upstream `ci-windows.yml`의 Windows x64(MSYS2 UCRT64) 빌드를 따른다. 문서·테스트·서명·CPack(WiX/NSIS/ZIP)은 뺐다.
- `BUILD_WERROR`는 끈다. MSYS2 패키지는 계속 갱신돼 upstream 태그가 시험한 것보다 새 버전이 깔리고(예: OpenSSL 4.1의 사용 중단 경고), 경고만으로 빌드가 멈추기 때문이다.
- 빌드 시간은 약 20분이다.
- zip은 upstream 설치 규칙(`cmake --install`, upstream "lite" zip과 같은 배치)으로 모은다: 루트에 본체 exe와 `zlib1.dll`, `tools/`(서비스 실행기, `audio-info`, `dxgi-info`), `scripts/`, `assets/`, `LICENSE`.

## 이름·위치 (설치기가 기대는 값)
- 본체: `<설치 루트>\remotePCR-Streamer.exe` (CMake 타깃은 그대로 `sunshine`, `OUTPUT_NAME`만 바꿈).
- 서비스 실행기: `<설치 루트>\tools\remotePCR-Streamer-svc.exe`, 서비스 이름 `remotePCR-Streamer`. 실행기는 자기 경로에서 두 단계(파일 이름, `tools`)를 잘라 설치 루트를 현재 디렉터리로 삼고, 본체를 상대 경로 `remotePCR-Streamer.exe`로 인자 없이 띄운다. 그래서 실행기는 반드시 `<설치 루트>\tools\` 아래에 있어야 한다. 실행기 로그는 `%TEMP%\sunshine.log`(LocalSystem이면 보통 `C:\Windows\Temp`).
- 설정: 본체 옆 `<설치 루트>\config\sunshine.conf`(Sunshine 기본 위치, `platf::appdata()` = 실행 파일 폴더`\config`). `credentials`, `apps.json`, `sunshine_state.json`, 로그 `sunshine.log`도 같은 폴더.
- 기본값 변경: `system_tray` = false, `origin_web_ui_allowed` = `pc`.
- 보이는 이름 「remotePCR Streamer」: 트레이 툴팁·알림 앱 이름·트레이 메뉴, exe 버전 정보(FileDescription·ProductName). 로그와 `PROJECT_NAME`(=Sunshine)은 그대로라 `--version` 로그는 「Sunshine version: …」으로 찍힌다.

## 라이선스
GPL-3.0 (Sunshine과 같음). `LICENSE` 파일을 zip에도 넣는다. 소스는 이 공개 저장소에서 제공한다.

## 우리 커밋 목록 (upstream v2026.914.233613 대비)

- `ci: remotePCR Windows 릴리스 워크플로 추가, upstream 워크플로 제거`: 태그 `v*-rpcr.*` 푸시로 Windows x64 zip을 빌드하고 릴리스를 만든다. upstream 워크플로·`dependabot.yml` 제거.
- `ci: BUILD_WERROR 끔`: MSYS2의 OpenSSL 4.1 사용 중단 경고(`src/crypto.cpp`)가 `-Werror`로 빌드를 멈춰서 끈다.
- `docs: REMOTEPCR.md 빌드 메모·커밋 목록`.
- `rpcr: 실행 파일 이름`: Windows 본체를 `remotePCR-Streamer.exe`로(`OUTPUT_NAME`). NVIDIA 앱 프로필 경로(nvprefs), upstream 방화벽·설치 스크립트와 그 테스트, 워크플로 검사 경로를 따라 바꿈.
- `rpcr: 서비스 실행기 이름`: `tools/remotePCR-Streamer-svc.exe`, 서비스 이름 `remotePCR-Streamer`, 띄우는 본체 `remotePCR-Streamer.exe`. 바로가기 실행 시 서비스를 여는 `entry_handler`, upstream 서비스 스크립트, 워크플로 검사 경로도 따라 바꿈.
- `rpcr: 기본값(트레이 끔, 관리 웹 이 PC만)`: `system_tray` false, `origin_web_ui_allowed` `pc`.
- `rpcr: 보이는 이름`: 트레이 툴팁·알림 앱 이름·메뉴·가상 HID 알림 문구, exe 버전 정보를 「remotePCR Streamer」로(트레이 단위 테스트 기대값 포함).
- `docs: REMOTEPCR.md 이름·위치, 커밋 목록 (rpcr.1)`.

## 릴리스
- `v2026.914.233613-rpcr.1`: `remotePCR-Streamer-2026.914.233613-rpcr.1-x64.zip`, SHA-256 `0910ecbc72d64987091302b66dfad407f14a1c4e54a028e38c0d7a1128691a81`.
