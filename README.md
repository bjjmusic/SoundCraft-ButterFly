# Just got your vocal takes back from the studio? Edit them in SoundCraft.

<img align="right" width="156" src="images/logo.webp" alt="SoundCraft ButterFly Edition logo">

**SoundCraft R50 · ButterFly Edition**  
Windows x64  ·  RC1  ·  Private listening and editing test

A fresh take on SoundCraft as a full MIDI and audio workstation. Pick the strongest lines from a stack of takes, fix a phrase against the backing track, then hand the producer one clean vocal file or a folder of individual clips.

[English guide](#start-with-a-vocal-take) · [한국어 안내](#korean) · [Download both editions](https://github.com/bjjmusic/SoundCraft-ButterFly/releases/tag/r50-rc1) · [Send feedback](https://github.com/bjjmusic/SoundCraft-ButterFly/issues/new)

<br clear="right">

> [!CAUTION]
> **Pro Tools compatibility is experimental. It is NOT perfect. Compatibility is NOT guaranteed.**  
> Work on a copy. Keep the original PTX and all its media. Always reopen the exported session in Pro Tools and listen through it before delivery. AAX plug-ins and their presets do not transfer automatically.

[![SoundCraft editing session with waveforms, MIDI lanes, realtime properties and instrument windows](images/session.webp)](images/session.webp)

*Click the session image to zoom in. Third-party instruments and effects shown are not included.*

## Start with a vocal take

1. **Choose your edition.** From [Releases](https://github.com/bjjmusic/SoundCraft-ButterFly/releases/tag/r50-rc1), download **one** ZIP. Extract the complete Portable ZIP into a writable folder and open **SoundCraft R50.exe**. For a per-user installation, extract the Setup ZIP and run the EXE inside. Both use Windows x64 and .NET Framework 4.8. Python is bundled. No macOS build is available yet.
2. **Keep the originals safe.** For WAV files, use File → New and pick a parent folder and project name. Import the takes and backing track. For a PTX, open a copy with File → Open and save a native .scraft master. Keep projects outside the application folder.
3. **Make the edit.** Choose phrases, trim breaths, and listen across the cuts. Need a pickup? Select the phrase, Alt-click before it for pre-roll and after it for post-roll. Arm the track and press Num 3. Hear the lead-in, record the selection and listen to the transition out.
4. **Choose what to send.** For a continuous dry vocal, select the delivery range including the leading silence and press Alt+Shift+3. To include insert effects, use Commit first. Select the resulting clips and press Ctrl+Shift+K for individual WAV files.

| You need | Use | What to check |
|---|---|---|
| One continuous file per track | Consolidate Clip | Includes gaps. Excludes track inserts. |
| A printed instrument or processed vocal | Commit | Includes inserts. Send returns are separate. Entire Track hides and deactivates the source. |
| Reverb on just one word | AudioSuite → Process | Include room for the tail in your selection. |
| Editable audio in another DAW | Embedded PCM AAF | Active playlists only. Send MIDI separately. Start with PCM WAV. |
| A new Pro Tools session | File → Save Session Copy In → PTX | Include Audio Files. Check the conversion report and reopen the copy. |

## What changed from SoundCraft 0.21.0?

- **Session exchange.** Import PTX or start a new session and write a fresh PTX from selected tracks. Verify clip positions, fades, playlists, tempo, MIDI, routes, automation and offline files separately. Import and export support differ.
- **MIDI editing.** Stack velocity, modulation and sustain lanes, resize them and draw or move points together. Edited sustain points use 0 or 127. Try transposition and quantization in Real-Time Properties before writing to notes.
- **Recording.** Click Arm to switch MIDI instruments, Shift-click to layer them. MIDI Merge adds a pass. Turn it off for replacement recording. Stop before changing modes. Turn rolls off for continuous looping.
- **Mixing.** Assign multiple routes in order, create a matching Aux and bus from a Send, and watch volume, stereo pan and send levels follow automation. Latch continues writing after you let go. Switch to Read to check your pass.
- **Plug-ins.** Search by name or vendor. Click the dot for insert options or the name for the editor. Click the Send letter for routing and removal or the bus name for its fader. Scan Waves shows shell-specific results.

## Keyboard shortcuts

Num means the numeric keypad with Num Lock on. Use the top row for the editing tools. Assignments can be changed under Setup → Keyboard Shortcuts.

| Shortcut | Action |
|---|---|
| Ctrl+N / Ctrl+Shift+N | New session / new track |
| Ctrl+Space or Num 3 / Ctrl+Num 1 | Record / floating transport |
| Enter / Num Enter | Return to start / add marker |
| Ctrl+1, 2, 3, 4, 5 | Zoom, Trim, Selector, Grabber, Scrubber |
| Ctrl+6 / Ctrl+7 | Pencil / Smart Tool |
| Alt+0 / Alt+T / Alt+Num 4 | Quantize / Transpose / MIDI Real-Time Properties |
| Ctrl+V / Alt+M | Replace MIDI in Slip or Grid / merge MIDI |
| Ctrl+Alt+↑↓ / Ctrl+Alt+←→ | Track height / track view |
| Alt / Alt+Shift / Ctrl+Alt+Shift while choosing a route | All compatible tracks / selected tracks / sequential routing |
| Ctrl+click / Ctrl+Alt+click an insert | Bypass / make inactive |
| Alt+Shift+3 / Ctrl+Shift+K / Ctrl+Shift+U | Consolidate / export clips / review unused media |

## Before you test

> [!WARNING]
> A Windows system froze near an Omnisphere editor request. The cause remains unknown. **Keep the native editor block enabled and do not try to reproduce the freeze.** Safe Open - VST3 Off.cmd can mark VST3 slots inactive when opening a copy. It does not isolate all plug-in code. Save recovered work under a new name.

- RC1 uses the bundled WAV conversion path without FFmpeg. AAF converts 32-bit integer and float WAV to 24-bit PCM. Peaks above full scale may clip. Test a short excerpt first.
- Media cleanup moves files to Unused Audio Files. Other projects and old saves can still depend on those files. Back up the whole session first.
- The portable and installed editions share a plug-in cache. Scan only trusted plug-ins. A successful scan does not guarantee stable playback. Use No Audio.cmd if the driver prevents startup.
- [Report a result](https://github.com/bjjmusic/SoundCraft-ButterFly/issues/new) with the edition, Windows version, interface, buffer, plug-in or Pro Tools version, steps and expected vs. actual behavior. Successful tests help too. Please omit client names, unreleased recordings and private paths.
- **Collaboration.** The full ButterFly development repository remains private. Developers interested in improvements or a macOS port may open an issue describing their plans and test environment. We can share relevant source individually after discussing the collaboration. Third-party licenses and their source obligations still apply.

Based on [SoundCraft](https://github.com/storytold/soundcraft) by the ArtCraft Team and contributors. ButterFly developed this edition with OpenAI Codex and DeepSeek. PTX writing uses the MIT-licensed [ptx-session-kit](https://github.com/knobmob/ptx-session-kit) by John Forward (jbl>>FF) / knobmob prod., with a local BWF UMID change. PTX import and AAF export are separate components. This is an independent project, unaffiliated with Avid or the original team.

---

<a id="korean"></a>

# 녹음실에서 보컬 데이터를 받아 오셨다고요? 이제 사크로 편집하세요.

**SoundCraft R50 · ButterFly Edition**  
Windows 64비트 전용 · RC1 · 비공개 테스트

보컬 테이크를 고르는 순간부터 마지막 피아노 한 음을 다듬을 때까지. **사운드크래프트가 본격적인 MIDI·오디오 워크스테이션으로 다시 태어났습니다.**

[테스트 버전 받기](https://github.com/bjjmusic/SoundCraft-ButterFly/releases/tag/r50-rc1) · [실행 화면 크게 보기](images/session.webp) · [테스트 결과 남기기](https://github.com/bjjmusic/SoundCraft-ButterFly/issues/new)

> [!CAUTION]
> **Pro Tools 호환은 절대 완벽하지 않습니다. 호환성을 보장하지 않습니다.**  
> 반드시 원본 PTX와 오디오 전체를 백업하고 복사본으로 작업하세요. 내보낸 파일은 전달 전에 Pro Tools에서 다시 열어 들어 보세요. AAX 플러그인과 프리셋은 자동으로 옮겨지지 않습니다.

## 녹음실에서 받아 온 보컬, 이렇게 편집해 보세요

1. **두 ZIP 중 하나를 선택하세요.** 설치 없이 쓰려면 Portable ZIP 전체를 쓰기 가능한 빈 폴더에 풀고 **SoundCraft R50.exe**를 실행하세요. 설치하려면 Setup ZIP을 풀고 안에 있는 EXE를 실행하세요. Windows x64와 .NET Framework 4.8이 필요합니다. Python은 포함돼 있습니다. 화면에 보이는 상용 악기와 플러그인은 별도입니다.
2. **작업 폴더를 만드세요.** WAV로 받았다면 File → New에서 위치와 곡명을 정하고 반주와 보컬을 불러오세요. PTX로 받았다면 File → Open으로 사본을 열고 .scraft 작업본을 저장하세요. 프로젝트는 프로그램 폴더 밖에 보관하세요.
3. **마음에 드는 테이크를 골라 보세요.** 1절은 첫 테이크에서, 후렴은 세 번째 테이크에서 골라 이어 붙이고 호흡과 연결을 들어 보세요. 다시 부를 한 소절이 있다면 그 구간을 선택한 뒤 앞과 뒤를 각각 Alt+클릭하세요. 녹음 대기 후 숫자패드 3을 누르면 앞부분을 들으며 준비하고 선택한 구간만 녹음한 뒤 뒷부분까지 확인할 수 있습니다.
4. **받는 사람이 원하는 형태로 보내세요.** 반주와 시작점을 맞추려면 곡의 처음부터 필요한 끝까지 무음도 포함해 선택하고 Alt+Shift+3으로 합치세요. 효과까지 필요하면 먼저 Commit하세요. 완성된 클립을 선택하고 Ctrl+Shift+K를 누르면 클립마다 WAV를 만들 수 있습니다.

| 원하는 결과 | 기능 | 알아둘 점 |
|---|---|---|
| 여러 조각을 한 파일로 | Consolidate Clip | 빈 구간도 포함합니다. 트랙 인서트는 제외합니다. |
| 악기나 보컬에 걸린 효과까지 오디오로 | Commit | 센드 리턴은 별도입니다. 전체 트랙 커밋은 원본을 숨기고 비활성화합니다. |
| 한 단어에만 리버브 적용 | AudioSuite → Process | 잔향이 남을 시간까지 선택하세요. |
| 다른 DAW로 오디오 편집 위치 전달 | 내장 PCM AAF | 활성 플레이리스트 중심입니다. MIDI는 별도로 보내세요. |
| 새 Pro Tools 세션 전달 | File → Save Session Copy In → PTX | Audio Files도 함께 전달하고 변환 보고서를 확인하세요. |

## 원본에서 무엇이 달라졌나요?

- **세션 교환** — PTX를 불러오거나 사크에서 새로 시작한 작업을 선택 트랙만 골라 PTX로 만들 수 있습니다. 읽기와 쓰기의 지원 범위가 다릅니다. 클립 위치, 페이드, 플레이리스트, 템포, MIDI, 라우팅, 자동화와 누락 파일을 확인하세요.
- **MIDI 편집** — 건반 세기, 모듈레이션, 서스테인을 여러 줄로 펼쳐 그리거나 한꺼번에 옮길 수 있습니다. 수정한 페달 값은 0 또는 127입니다. 실시간 속성에서 음정과 박자를 먼저 들어 본 뒤 노트에 적용하세요.
- **녹음** — MIDI 악기는 녹음 대기 버튼을 클릭해 전환하고 Shift+클릭으로 추가합니다. MIDI Merge를 켜면 덧녹음하고 끄면 기존 연주를 교체합니다. 정지 후 전환하세요. 연속 반복할 때는 프리롤과 포스트롤을 끄세요.
- **믹싱** — 여러 트랙의 입출력을 순서대로 지정하고 Send에서 새 Aux와 버스를 함께 만들 수 있습니다. 볼륨, 좌우 팬과 센드 레벨이 자동화를 따라갑니다. Latch는 손을 떼도 계속 기록하므로 작업 후 Read로 돌려 확인하세요.
- **플러그인** — 이름과 제조사로 검색하세요. 인서트 왼쪽 점은 관리 메뉴, 이름은 편집 창을 엽니다. Send 문자는 라우팅·제거 메뉴, 버스 이름은 페이더를 엽니다. Waves는 Scan Waves에서 셸별 결과를 확인할 수 있습니다.

## 자주 쓰는 단축키

Num은 오른쪽 숫자패드입니다. Num Lock을 켜세요. 편집 도구는 키보드 상단 숫자열을 사용합니다. 사용자 설정은 Setup → Keyboard Shortcuts에서 확인하세요.

| 단축키 | 기능 |
|---|---|
| Ctrl+N / Ctrl+Shift+N | 새 세션 / 새 트랙 |
| Ctrl+Space 또는 Num 3 / Ctrl+Num 1 | 녹음 / 트랜스포트 창 |
| Enter / Num Enter | 곡 처음으로 / 마커 추가 |
| Ctrl+1, 2, 3, 4, 5 | 확대, 다듬기, 범위 선택, 이동, 스크럽 |
| Ctrl+6 / Ctrl+7 | 펜슬 / 스마트 툴 |
| Alt+0 / Alt+T / Alt+Num 4 | 박자 맞추기 / 음정 변경 / MIDI 실시간 속성 |
| Ctrl+V / Alt+M | Slip·Grid에서 MIDI 교체 / 기존 MIDI와 합치기 |
| Ctrl+Alt+↑↓ / Ctrl+Alt+←→ | 트랙 높이 / 트랙 보기 전환 |
| 경로 선택 시 Alt / Alt+Shift / Ctrl+Alt+Shift | 전체 호환 트랙 / 선택 트랙 / 순차 배정 |
| 인서트 Ctrl+클릭 / Ctrl+Alt+클릭 | 효과 우회 / 비활성화 |
| Alt+Shift+3 / Ctrl+Shift+K / Ctrl+Shift+U | 클립 통합 / WAV 추출 / 미사용 파일 검토 |

## 테스트 전에 꼭 읽어 주세요

> [!WARNING]
> Omnisphere 편집 창을 여는 시점에 Windows 전체가 멈춘 사례가 있습니다. 원인은 아직 밝혀지지 않았습니다. **기본 창 차단을 유지하고 재현을 시도하지 마세요.** 복구할 때는 Safe Open - VST3 Off.cmd로 사본을 열고 다른 이름으로 저장하세요. 모든 플러그인 실행을 격리하는 기능은 아닙니다.

- RC1은 FFmpeg 없이 내장 WAV 변환 경로를 사용합니다. AAF에 넣는 32비트 정수와 부동소수점 WAV는 24비트 PCM으로 변환합니다. 0 dBFS를 넘는 신호는 잘릴 수 있습니다. 먼저 짧은 구간을 시험하세요.
- 미사용 파일 정리는 Unused Audio Files로 파일을 이동합니다. 과거 저장본과 다른 세션에서 필요한 파일도 있을 수 있으니 먼저 백업하세요.
- 두 버전은 플러그인 캐시를 공유합니다. 신뢰하는 플러그인만 스캔하세요. 오디오 장치 때문에 실행이 어렵다면 No Audio.cmd를 사용하세요.
- [사용 결과](https://github.com/bjjmusic/SoundCraft-ButterFly/issues/new)에 설치 형태, Windows 버전, 오디오 장치와 버퍼, 플러그인 및 Pro Tools 버전, 작업 순서와 결과를 적어 주세요. 정상 작동 사례도 환영합니다. 의뢰인 이름, 미공개 음원, 개인 경로가 담긴 로그는 올리지 마세요.

## 함께 개발하고 싶으신가요?

현재 Windows용 테스트 버전만 제공합니다. ButterFly의 전체 개발 저장소는 비공개로 유지합니다. 기능 개선, 플러그인 호환성 연구 또는 **macOS 이식**에 참여하실 분은 개발 계획과 테스트 환경을 알려 주세요. 협업 범위를 논의한 뒤 필요한 소스 코드를 개별적으로 공유할 예정입니다. 외부 구성 요소에는 각각의 라이선스와 소스 제공 조건이 적용됩니다.

원본 [SoundCraft](https://github.com/storytold/soundcraft)는 ArtCraft Team과 기여자들이 개발했습니다. ButterFly가 OpenAI Codex와 DeepSeek를 활용해 이 버전을 제작했습니다. PTX 쓰기에는 John Forward (jbl>>FF) / knobmob prod.의 MIT 라이선스 [ptx-session-kit](https://github.com/knobmob/ptx-session-kit)을 사용하고 BWF 미디어 식별 정보 보존을 개선했습니다. PTX 읽기와 AAF 변환은 별도 구성 요소입니다. Avid 또는 원 개발팀의 공식 배포판이 아닙니다.
