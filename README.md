<p align="center"><img src="assets/steamslice.png" width="96" alt="SteamSlice 로고"></p>
<h1 align="center">SteamSlice</h1>
<p align="center"><b>하나의 움직이는 그림을, 스팀 전시대의 다섯 조각으로.</b><br>GIF와 동영상 구간을 스팀 프로필 창작마당 전시대용으로 만드는 Windows 프로그램입니다.</p>

<p align="center">
  <a href="https://github.com/deuxdoom/SteamSlice/releases/latest"><img src="https://img.shields.io/github/v/release/deuxdoom/SteamSlice?style=flat-square&amp;logo=github&amp;label=RELEASE&amp;labelColor=1a2230&amp;color=0078a6" alt="최신 버전"></a>
  <a href="https://github.com/deuxdoom/SteamSlice/releases"><img src="https://img.shields.io/github/downloads/deuxdoom/SteamSlice/total?style=flat-square&amp;logo=github&amp;label=DOWNLOADS&amp;labelColor=1a2230&amp;color=7654bd" alt="전체 다운로드"></a>
  <img src="https://img.shields.io/badge/WINDOWS-10%20%2F%2011%20x64-0078a6?style=flat-square&amp;labelColor=1a2230" alt="Windows 10/11 x64">
  <img src="https://img.shields.io/badge/PORTABLE-ZIP-7654bd?style=flat-square&amp;labelColor=1a2230" alt="설치 없이 실행">
</p>

<p align="center"><a href="assets/main-window.png"><img src="assets/main-window.png" width="880" alt="SteamSlice 1.1.0에서 도형 영상과 GIF를 처리한 뒤 1번 조각의 경로를 복사하는 화면"></a></p>

<p align="center">
  <a href="https://github.com/deuxdoom/SteamSlice/releases/download/v1.1.0/SteamSlice_v110.zip"><img src="https://img.shields.io/badge/Windows%20ZIP-다운로드-0078a6?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Windows ZIP 바로 다운로드"></a>
  <a href="https://deuxdoom.github.io/SteamSlice/"><img src="https://img.shields.io/badge/소개%20페이지-263447?style=for-the-badge" alt="소개 페이지"></a>
</p>
<p align="center">현재 공개 버전: <a href="https://github.com/deuxdoom/SteamSlice/releases/tag/v1.1.0"><b>v1.1.0</b></a> · Windows 10/11 x64<br>ZIP 전체를 풀고 SteamSlice.exe를 실행하세요. bin 폴더도 함께 있어야 합니다.</p>

<p align="center"><a href="#빠른-시작">빠른 시작</a> · <a href="#주요-기능">주요 기능</a> · <a href="#설정과-트레이">설정과 트레이</a> · <a href="#업데이트">업데이트</a> · <a href="CHANGELOG.md">변경 기록</a> · <a href="#license">라이선스</a></p>

## 📌 소개

스팀 창작마당 전시대의 다섯 칸에 하나의 애니메이션을 이어서 표시합니다. 원본을 규격에 맞게 자르고 용량을 맞춘 다음, 등록 안내를 따라 사용자가 직접 업로드합니다.

## 💻 시스템 요구 사항

- Windows 10/11 x64. 배포본에는 Python·Qt·Gifsicle·FFmpeg가 포함됩니다.
- 프로그램 폴더에 쓰기 권한이 있어야 설정 저장과 자동 업데이트를 사용할 수 있습니다.
- 미디어 처리는 PC 안에서 이루어집니다. 업데이트 확인·다운로드와 GitHub·스팀 페이지 열기에 인터넷을 사용합니다.

<a id="빠른-시작"></a>

## 🚀 빠른 시작

1. [Windows ZIP](https://github.com/deuxdoom/SteamSlice/releases/download/v1.1.0/SteamSlice_v110.zip)을 받아 **전체 압축을 풉니다**.
2. `SteamSlice.exe`를 실행하고 **파일 추가**나 끌어다 놓기로 GIF 또는 동영상을 넣습니다. 여러 파일도 함께 넣을 수 있습니다.
3. 목록에서 동영상을 선택하고 위쪽 시작·아래쪽 끝 손잡이로 구간을 고릅니다. 가운데 막대를 끌면 구간 길이를 유지하며 이동합니다.
4. 저장 위치를 확인하고 **5조각 만들기** 또는 **연속 만들기**를 누릅니다. 기본 위치는 프로그램 옆 `output/<이름>_steam`이며 다른 위치도 선택할 수 있습니다.
5. 완성된 폴더에서 조각을 확인하고 등록 안내에 따라 **1 → 5** 순서로 올립니다. 1번이 가장 왼쪽 조각입니다.

<a id="주요-기능"></a>

## ✨ 주요 기능

| 기능 | 동작 |
|---|---|
| GIF·동영상 | GIF, MP4, MKV, MOV, WebM, AVI, M4V, WMV, TS · 4K 입력 · PQ/HLG HDR → SDR 보정 |
| 구간 선택 | 동영상 0.2~30초 · 기본 6초 · FPS 25/20/10 |
| 5분할 | 폭 188px, 간격 4px, 원본 비율에 따른 높이 · 16:9 기준 188×537 |
| 용량 맞춤 | 조각당 5,000,000바이트 이하 · 압축 → 128/64/32색 → 재생 시간을 보존한 프레임 감축 |
| 여러 파일 | 파일 추가·다중 끌어다 놓기 · 영상별 구간·FPS · 순차 처리 · 목록에서 결과 확인 |
| 결과 확인 | 폴더 열기 · 경로 복사 · 조각 드래그 · Tab으로 조각을 선택하고 Enter나 스페이스바로 탐색기에서 표시 |
| 등록 준비 | 페이지를 열 때 명령어 복사 선택 · 조각별 경로 복사와 현재 번호 표시 · 직접 등록 |
| 화면 | 밝은/어두운 테마 · 별도 설정·정보 창 · 상태가 바뀌어도 고정된 작업 영역 |
| 작업 제어 | 백그라운드 처리 · 취소 · 단일 실행 · 트레이 복원·종료 |

GIF의 총 재생 시간을 유지합니다. 변화가 없는 장면은 최적화 중 합쳐질 수 있으며, 용량을 맞추기 위한 프레임 감축은 움직임을 덜 부드럽게 만들 수 있습니다. 압축 시작값은 0~200(기본 80)이며 고급 설정은 항상 표시됩니다. 모든 단계로도 5MB를 맞추지 못하면 짧은 구간이나 낮은 FPS를 사용하도록 안내합니다.

**파일 추가**나 끌어다 놓기로 여러 파일을 넣고 목록에서 영상별 구간과 FPS를 정한 뒤 **연속 만들기**를 누릅니다. 목록 순서대로 처리하며 한 파일이 실패해도 다음 파일로 진행합니다. 취소하면 완료한 파일의 결과는 보존합니다. 완료 후 목록에서 파일을 선택해 조각·저장 폴더·실패 원인을 확인할 수 있습니다. 같은 이름과 구간 때문에 저장 폴더가 겹치면 원본 이름을 다르게 지정해야 합니다.

입력 파일과 다른 작업의 결과 경로가 겹치면 저장 위치를 바꾸세요. 결과 파일과 이름이 같은 폴더나 링크도 교체하지 않습니다. 파일 읽기를 취소했거나 읽기에 실패한 경우 **파일 추가**로 같은 파일을 다시 선택할 수 있습니다.

<a id="설정과-트레이"></a>

## ⚙️ 설정과 트레이

상단 **설정**에서 밝은/어두운 테마, 최소화 시 트레이 사용, 시작 시 업데이트 확인을 바꿉니다. 설정과 최근 입력 폴더·사용자 지정 저장 위치는 프로그램 옆 `settings.json`에 저장됩니다. 저장할 수 없으면 안내를 표시합니다.

- 최소화 버튼 또는 상단 **트레이**로 창을 숨깁니다. 트레이를 쓸 수 없는 환경에서는 창을 숨기지 않습니다.
- 트레이 아이콘을 더블 클릭하거나 **메인 창 복원**을 선택하면 돌아옵니다.
- 트레이 메뉴에서 설정·프로그램 정보·업데이트 확인·GitHub 저장소·종료를 사용할 수 있습니다.
- 창의 **X**는 종료 여부를 확인합니다. 트레이의 **종료**는 바로 종료하며 진행 중인 작업을 취소하고 Gifsicle·FFmpeg·작업 스레드를 정리합니다.
- 다시 실행하면 새 창을 만들지 않고 기존 창을 복원합니다. 서로 다른 폴더에 있는 배포본도 같은 사용자 세션에서 중복 실행을 막습니다.

<a id="업데이트"></a>

## 🔄 업데이트

실행 후 백그라운드에서 정식 GitHub 릴리스를 확인합니다. 새 버전은 상태줄과 트레이로 알려 주며, **설정 → 업데이트 확인**에서 설치를 시작합니다. 자동 확인은 설정에서 끌 수 있습니다.

1. 해당 버전의 ZIP을 내려받으며 크기와 SHA-256을 검사합니다.
2. GitHub 자산의 `digest`와 릴리스 본문의 SHA-256이 일치하는지 확인합니다. 값이 없거나 다르면 교체하지 않습니다.
3. ZIP 경로, 실행 파일, 라이브러리, Qt JPEG 플러그인, 라이선스와 타사 고지를 검사하고 기존 앱을 정상 종료합니다.
4. `SteamSlice.exe`와 `bin/`을 백업·교체하고 다시 실행합니다. 교체에 실패하면 이전 파일을 복원합니다. 복원도 실패하면 `update-workspace/backup/`에 남은 파일을 확인하세요.

`settings.json`, `output/`, 사용자 지정 저장 폴더는 보존합니다. 준비·백업은 `update-workspace/`에 두며 완료 결과 확인 후 정리합니다. 소스 실행에서는 자동 교체를 하지 않습니다.

### 받은 파일 확인

릴리스에 ZIP과 `.zip.sha256` 파일을 함께 제공합니다. 릴리스 본문의 확인값과 아래 명령 결과를 대조할 수도 있습니다.

```powershell
Get-FileHash .\SteamSlice_v110.zip -Algorithm SHA256
```

## 🎮 스팀에 등록하는 방법

조각마다 아래 과정을 직접 반복합니다. 프로그램에서 업로드 페이지를 열고 명령어를 복사할 수 있습니다.

### 등록 준비 도우미

1. **열 때 복사**를 선택하면 **업로드 페이지 열기**로 브라우저를 열 때 아래 명령어도 복사합니다. 기본값은 꺼짐입니다.
2. 명령어를 사용한 뒤 **1번 파일 경로 복사**를 누르세요. 파일 선택 창의 **파일 이름** 칸에 붙여 넣으면 조각을 찾을 수 있습니다. 강조된 조각을 직접 끌어다 놓아도 됩니다.
3. 다음 조각을 올릴 때는 새 페이지에서 명령어를 먼저 사용하세요. 그런 다음 **다음 복사**를 누르면 다음 번호로 이동하면서 경로를 복사합니다. **이전 복사**로 돌아갈 수 있습니다. 명령어와 경로는 같은 클립보드를 사용합니다.

목록에서 파일을 바꿔도 결과별로 선택한 번호를 기억합니다. 강조 표시는 현재 선택한 조각입니다. 실제 업로드 여부는 확인하지 않으며 로그인, 명령어 실행, 파일 제출과 전시대 배치는 직접 합니다.

### 조각별 등록 순서

1. [아트워크 업로드 페이지](https://steamcommunity.com/sharedfiles/edititem/767/3/)를 엽니다.
2. `F12`를 눌러 Console 탭을 열고 아래 명령어를 붙여 넣은 뒤 `Enter`를 누릅니다. 붙여넣기가 막히면 `allow pasting`을 먼저 입력합니다.

   ```js
   $J('[name=consumer_app_id]').val(480);$J('[name=file_type]').val(0);$J('[name=visibility]').val(0);
   ```

3. 제목을 입력하고 조각 파일을 선택하여 올립니다.

다섯 조각을 모두 올린 다음, 프로필 편집 화면에서 `내 창작마당` 전시대를 선택하고 칸을 왼쪽부터 1번 ~ 5번 조각으로 지정합니다.

> 이 명령어는 편법적인 방법이지만 약관 위반은 아니므로, 계속 등록할 수 있습니다. 명령어는 조각을 올릴 때마다 다시 입력해야 합니다.

## 결과물 규격

| 항목 | 값 |
|---|---|
| 조각 크기 | 188 × 537 px (16:9 원본 기준), 5개 |
| 전체 폭 | 956 px (조각 사이 간격 4 px) |
| 조각당 용량 | 5,000,000바이트 이하 |
| 파일 끝 처리 | 마지막 바이트를 `3B`에서 `21`로 변경 (조각 양쪽에 검은 테두리가 생기는 현상을 방지) |

## 🛠️ 소스 실행과 빌드

Python 3.12 이상과 Windows가 필요합니다. Gifsicle은 `tools/gifsicle.exe`, FFmpeg는 `tools/ffmpeg.exe`를 사용합니다. FFmpeg는 소스 실행 시 시스템 PATH에서도 찾습니다.

```powershell
python -m pip install -r requirements.txt
python -m steamslice
python -m steamslice input.gif
python -m steamslice clip.mp4 --start 10 --end 16 --fps 25
```

CLI는 소스 실행 기준입니다. 콘솔이 없는 Windows 배포용 EXE는 GUI로 실행하세요.

`--start`, `--end`, `--fps`는 동영상에만 적용합니다. 시작 시각은 기본 0초, FPS는 기본 25입니다. 끝 시각을 생략하면 지정한 시작부터 영상 끝까지 최대 30초를 사용합니다.

```powershell
python tools/make_icon.py       # 로고 SVG를 수정한 경우
python tools/make_ui_icons.py   # 앱 아이콘 SVG·색을 수정한 경우
python tools/build.py
```

`dist/SteamSlice/`에 `SteamSlice.exe`와 `bin/`, `dist/`에 `SteamSlice_v110.zip`과 `.zip.sha256`이 생성됩니다. 빌드 스크립트는 로컬 릴리스 문서의 SHA-256도 갱신합니다. 배포 ZIP에는 사용자 설정과 결과 파일을 넣지 않습니다.

```powershell
python -m unittest discover -s tests
python tests/verify.py
```

단위 시험은 필요한 미디어를 직접 생성하며 Qt·FFmpeg·Gifsicle을 사용합니다. 핵심 처리 검증에는 저장소에 포함되지 않은 시험용 `GIFs/output3.gif`가 필요합니다. 두 명령은 순서대로 실행하세요.

## 📚 문서

- [변경 기록](CHANGELOG.md) · [GitHub 릴리스](https://github.com/deuxdoom/SteamSlice/releases) · [소개 페이지](https://deuxdoom.github.io/SteamSlice/)

<a id="license"></a>

## 📜 라이선스 및 저작권

**Copyright © 2026 deuxdoom.**

| 항목 | 내용 |
| --- | --- |
| 배포 형태 | 오픈소스 (GPL-3.0 라이선스) |
| 소스 코드 | 공개 |

- **허용:** 누구나 무료로 사용·복제·수정·배포할 수 있으며, 상업적으로 이용할 수도 있습니다.
- **조건:** 실행 파일이나 수정한 버전을 배포할 때는 GPL-3.0 조건을 그대로 적용하고 해당 소스 코드를 함께 제공해야 합니다. 소프트웨어는 어떠한 보증 없이 있는 그대로 제공됩니다.
- **전문:** [LICENSE](LICENSE)

### 제3자 구성 요소

함께 배포하는 제3자 구성 요소는 각자의 라이선스를 따르며, 위 조건은 그 라이선스가 부여하는 권리를 제한하지 않습니다. 구성 요소와 라이선스는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 정리했습니다.

- 앱 아이콘은 Microsoft Fluent UI System Icons를 용도별로 색칠했으며, GitHub 링크는 공식 Octicon을 사용합니다.

### 상표

Steam은 Valve Corporation의 상표입니다. SteamSlice는 독립적으로 만든 비공식 프로그램이며, 해당 기업과 제휴하거나 승인을 받지 않았습니다.
