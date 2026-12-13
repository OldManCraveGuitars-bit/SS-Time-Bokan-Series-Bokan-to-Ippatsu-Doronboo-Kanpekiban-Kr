![타이틀 화면](screenshots/01-title.png)

# 타임 보칸 시리즈 — 보칸 일발! 도론보 완벽판

**세가 새턴 · 비공식 한글화 V1.01 정식 버전**
**한글화 · 기타 깎는 노인**

1997년 일본판 *Time Bokan Series - Bokan to Ippatsu! Doronbow Kanpekiban*의 비공식 한국어 패치입니다. 원작의 도트 그림과 분위기를 살리는 방향으로 메뉴, 게임 내 문구, 영상 자막과 엔딩을 작업했습니다.

## V1.01 변경 사항

2스테이지 보스를 쓰러뜨린 뒤 기체만 깜빡이고 다음 화면으로 넘어가지 않는다는 [실기 제보](https://github.com/OldManCraveGuitars-bit/SS-Time-Bokan-Series-Bokan-to-Ippatsu-Doronboo-Kanpekiban-Kr/issues/2)에 대응한 수정입니다.

일본판과 한글판 V1.0 모두 클리어 음악의 CD 탐색 신호를 놓치면 계속 기다리는 경로가 있었습니다. V1.01은 이미 음악이 재생 중이면 잠시 확인한 뒤 진행합니다. 재생 신호가 오지 않아도 대기를 끝냅니다. 같은 방식으로 신호를 기다리는 8개 스테이지와 옵션 프로그램의 총 21곳에 적용했습니다.

**기존 V1.0 사용자는 새 EXE에서 기존 `Bokan-KR.cue`를 선택하면 됩니다.** 새 출력 폴더에서 게임을 다시 부팅하세요. 일반 세이브는 계속 사용할 수 있습니다. 이전 스테이트를 불러오면 수정 전 코드도 함께 복원될 수 있습니다.

**특별한 오류가 발견되지 않는 한 추가 업데이트는 예정되어 있지 않습니다.**

## 다운로드와 적용

[**V1.01 정식 배포 다운로드**](https://github.com/OldManCraveGuitars-bit/SS-Time-Bokan-Series-Bokan-to-Ippatsu-Doronboo-Kanpekiban-Kr/releases/tag/v1.01) · [전체 패키지 바로 받기](https://github.com/OldManCraveGuitars-bit/SS-Time-Bokan-Series-Bokan-to-Ippatsu-Doronboo-Kanpekiban-Kr/releases/download/v1.01/Bokan-KR-V1.01.zip)

| 파일 | 용도 |
|---|---|
| `Bokan-KR-V1.01.zip` | EXE 패처, 두 가지 BPS, 클리어 세이브, 설명서와 라이선스 |
| `Bokan-KR-Patcher-V1.01.exe` | 일본판과 기존 한글판 V1.0을 자동으로 구분하는 Windows 64비트용 패처 |
| `Bokan-KR-V1.01.bps` | 일본판 Track 01용 BPS |
| `Bokan-KR-V1.0-to-V1.01.bps` | 한글판 V1.0 Track 01용 업데이트 BPS |
| `Bokan-KR-V1.01-Clear-Save.zip` | 매우 어려움 클리어 세이브와 적용 설명서 |
| `Bokan-KR.srm` | 바로 복사할 수 있는 같은 세이브 |
| `SHA256SUMS.txt` | 배포 파일별 SHA-256 목록 |

1. **일본판 또는 한글판 V1.0의 40트랙 분할 BIN/CUE**를 준비합니다.
2. **`Bokan-KR-Patcher-V1.01.exe`**를 실행하고 입력 CUE를 선택합니다. Python 설치는 필요 없습니다.
3. 아직 없는 새 폴더를 출력 위치로 지정하고 **한글판 만들기**를 누릅니다. 패처가 입력 파일을 보존하고 40개 트랙을 검증합니다.
4. 새 폴더의 **`Bokan-KR.cue`**를 실행합니다. 폴더를 옮길 때는 CUE와 40개 BIN을 함께 옮기세요.

출력에 약 463 MiB가 필요합니다. 패처는 CHD와 단일 BIN을 지원하지 않습니다. 원본 게임, BIOS와 음악 트랙은 배포물에 포함되지 않습니다.

직접 BPS 도구를 사용하는 경우 위 표에서 입력판에 맞는 패치 하나만 골라 Track 01에 적용하세요. 원본 음악 트랙과 인덱스를 유지하고 CUE의 첫 FILE 이름을 결과 BIN에 맞추세요. EXE로 적용했다면 BPS를 따로 사용할 필요가 없습니다.

### 에뮬레이터 호환성

**RetroArch의 Beetle Saturn 코어를 권장합니다.** Yabause v0.9.15에서는 일본판 원본도 1스테이지 보스 등장 구간에서 진행이 멈추는 호환성 문제가 확인됐습니다. V1.01의 Yabause 호환성은 확인하지 못했습니다.

## 확인 범위

Beetle Saturn v1.32.1에서 일본판과 V1.0에 CD 탐색 신호가 누락되는 상황을 만들어 진행 정지를 재현했습니다. V1.01에서는 정상 재생, 탐색 신호 누락, 재생 신호 누락 세 조건 모두 2스테이지 클리어 후 3스테이지 전투까지 진행했습니다. 2스테이지 보스 등장과 대사 구간에서도 신호 누락 시 진행을 확인했습니다.

8개 스테이지의 진입을 확인했습니다. 반복 시험에는 클리어 세이브와 테스트용 체력 조정을 사용했으며 배포 패치에는 체력 변경이 없습니다. **새턴 실기에서 제보 원인과 수정 효과는 아직 확인하지 못했습니다.** 모든 스테이지의 보스를 끝까지 플레이한 결과는 아닙니다.

일본판의 오디오 39개 트랙과 위치가 일치하며 데이터 트랙 56,293개 섹터의 EDC/ECC 검사와 75개 아카이브의 항목 378개 범위 검사를 통과했습니다. EXE와 Flips v198로 일본판과 V1.0을 각각 패치한 결과가 모두 같은 SHA-256으로 확인됐습니다.

![2스테이지 클리어](screenshots/07-stage2-clear.png)
![3스테이지 전투](screenshots/08-stage3.png)

## 게임이 너무 어려우면 클리어 세이브를 사용하세요

동봉된 **`Bokan-KR.srm`**은 **매우 어려움 클리어 플래그를 적용한 새턴 백업 RAM**입니다. Beetle Saturn에서 스테이지 선택 표시와 L/R 변경을 확인했습니다.

1. RetroArch를 **완전히 종료**합니다.
2. 기존 `Bokan-KR.srm`을 다른 폴더나 이름으로 **백업**합니다. 제공 세이브를 적용하면 기존 진행 기록과 옵션을 대체합니다.
3. 동봉 세이브를 RetroArch의 저장 파일 폴더로 복사합니다. 코어별 저장을 사용하면 보통 `saves/Beetle Saturn/Bokan-KR.srm`입니다. 실제 경로는 **설정 → 디렉터리 → 저장 파일**에서 확인하세요.
4. 게임 CUE와 세이브의 이름을 맞춥니다. `Bokan-KR.cue`에는 `Bokan-KR.srm`을 사용합니다. 게임 이름을 바꾸었다면 세이브도 같은 이름으로 바꿉니다.
5. 옛 스테이트를 불러오지 말고 게임을 새로 실행합니다.
6. **옵션에서 크레딧 수를 조정**하고, **메카 선택 화면 중앙의 STAGE 항목에서 L/R로 시작 스테이지를 선택**합니다.

이 파일은 스테이트(`.state`)가 아닌 일반 세이브(`.srm`)입니다. 다른 에뮬레이터에서는 저장 형식과 파일 이름이 다를 수 있습니다. 자세한 안내는 [클리어 세이브 설명서](clear-save/README.txt)에 있습니다.

![클리어 세이브 적용 후 스테이지 선택](screenshots/02-stage-select.png)

## 한글화 내용

- 타이틀, 메뉴와 옵션, 조작 안내, 메카 이름과 게임 중 문구
- 원본 영상과 일본어 음성을 유지한 한국어 자막
- 엔딩 크레딧과 마지막 카드의 **한글화 기타 깎는 노인** 표기
- 원작의 팔레트, 입체감과 글자 각도를 고려한 도트 이미지

일부 효과 그림은 원작의 표현을 유지했습니다. 작은 배경 간판과 장식 글씨 일부는 일본어 원본으로 남아 있습니다.

### 조작 안내

![한글 조작 안내](screenshots/03-controls.png)

### 영상 자막

![영상 한국어 자막](screenshots/04-subtitles.png)

### 게임 화면

![게임 플레이 화면](screenshots/05-gameplay.png)

### 엔딩

![한글화 크레딧](screenshots/06-ending.png)

## SHA-256

Track 01 크기는 132,401,136바이트입니다. 음악 트랙을 포함한 전체 목록은 [manifest.json](patch/manifest.json)에 있습니다.

| 대상 | SHA-256 |
|---|---|
| 일본판 Track 01 | `7c4dd865994bb9d70d83b038c61ce0d582e3ac4aa7914a98b6ec5f874a96636c` |
| 한글판 V1.0 Track 01 | `1ddc6d1ad98af2875bad8434dfd4356ac3fb16feed6fc717dccf92003c1fc5f4` |
| 한글판 V1.01 Track 01 | `ef80903b1077f373ba9d87f11fc467b5781ed87df84528d73e719cad01873b58` |

| 파일 | SHA-256 |
|---|---|
| `Bokan-KR-V1.01.zip` | `741c2bff59e06770184b15fec0a715beca9af8e17efb40f7ccc532f01ec133e1` |
| `Bokan-KR-Patcher-V1.01.exe` | `e7d09d450fddc16c4eabb347c5bef4814f7fbe2964edb2fb9a17615d6e441044` |
| `Bokan-KR-V1.01.bps` | `8aac4e3237010193c587cdb15e40c2c3a7be9543ac229711c24c8ddc0ac9df10` |
| `Bokan-KR-V1.0-to-V1.01.bps` | `b727289bf8736f52569fc09a3770a92ebf4a34314caf7a32816d92e31cfdbfa8` |
| `Bokan-KR-V1.01-Clear-Save.zip` | `7dbd53be5040e29df009450d1c5cc28d4df25a74dcc047b3dbb7efbc608818dc` |
| `Bokan-KR.srm` | `70975683d130655aede0334c0d0edc4fb867a11c949c12617627cf37451d6175` |

[SHA256SUMS.txt](SHA256SUMS.txt)로 배포 파일을 확인할 수 있습니다.

```powershell
Get-FileHash -Algorithm SHA256 .\Bokan-KR-V1.01.zip
```

패처 소스와 빌드 방법은 [패처 설명](patcher/README.md)에 있습니다. 폰트와 실행 환경의 [라이선스](licenses)를 포함했습니다. 게임의 권리는 원 권리자에게 있습니다.
