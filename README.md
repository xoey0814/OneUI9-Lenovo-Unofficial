# One UI 9.0 (Android 17) Lenovo Tablet Port — Changelog

> **Supported Devices:** **Lenovo Legion Y700 4Gen (`TB322FC`)** · **YogaPad Pro 12.7 (`TB520FU`)**  
> Locked Bootloader (`Verified Boot Green`) · **Play Integrity `3/3 STRONG` & Play Protect Certified (Non-Root)** · Widevine L1 · SELinux Enforcing · Unified Local OTA (Stock & KernelSU)

> 💡 **웹 버전 (기기 필터 · 한국어/English 전환 · Play Integrity 적용 원리 통합):** 👉 [패치내역 웹페이지 (Korean)](https://xoey0814.github.io/OneUI9-Lenovo-Unofficial/?lang=ko) · [English](https://xoey0814.github.io/OneUI9-Lenovo-Unofficial/?lang=en) · [설치·업데이트 가이드](https://xoey0814.github.io/OneUI9-Lenovo-Unofficial/?tab=guide&lang=ko) · [Install Guide (EN)](https://xoey0814.github.io/OneUI9-Lenovo-Unofficial/?tab=guide&lang=en) · [Play Integrity 원리](https://xoey0814.github.io/OneUI9-Lenovo-Unofficial/?tab=pi&lang=ko)
>
> **지원 범위:** 갤럭시 스토어·Good Lock·**DeX(유선·무선·단독)**·세컨드 스크린·**Smart View(무선 디스플레이)**·**보안 폴더**·**직장 프로필**·**삼성 헬스**·**삼성 TV 플러스**·**비루팅 Play Integrity `3/3 STRONG` & Play 프로텍트 기기 인증** 정상 작동  
> *(제외: 하드웨어 TEE/VaultKeeper/SAK 필수 Knox 서비스[삼성 패스·삼성 월렛·자동 차단·보안 Wi-Fi·갤러리 비공개 앨범], 퍼스널 데이터 인텔리전스, 온디바이스 오프라인 AI)*

---

## 한국어 패치내역 (버전을 클릭해 펼치기)

<details open>
<summary><strong>Release v1.20 (2027-01-02 · 최신)</strong> — FlipFont Enforcing 복구 · 갤러리 텍스트 추출(T 버튼) 크래시 수정 · 4단 화면 재생률 UI(최대/최적화 120Hz/일반/고정) · 블러 스터터·BoostFramework 개선 · 선명한 화면/자동밝기 3000ms · 144/165Hz 펜 호환성 · 스피커 저음 튜닝 · TB520FU 카메라 썸네일</summary>

#### 양 기기 공통
- **갤럭시 FlipFont 서체(기본 · 갤럭시 스토어 · 커스텀) Enforcing 완전 복구 (`system_ext_sepolicy.cil` · `system_ext_file_contexts`):**
  - 레노버 무변조 `/vendor`에 삼성 순정 `app_fonts_data_file` (`/data/app_fonts`) 정책이 없어 폰트 변경 시 Enforcing에 차단되던 문제를 `SM-X840` 순정 기준 14규칙 + `file_contexts` 정합으로 해결했습니다(`Permissive 0` · `strict neverallow +0`, 0 AVC).
- **삼성 갤러리 사진 텍스트 추출(`T` 버튼) 강제 종료(`SIGABRT`) 수정 (`libSmartScan.camera.samsung.so`):**
  - 카메라 사진(JPEG)에서 우하단 `T` 버튼을 누를 때 `DocumentScanner.findDocument` → `/system/lib64/libSmartScan.camera.samsung.so` (`NNet::init_net_options`)가 레노버 `/vendor`에 없는 삼성 전용 모델 경로(`""`)에 `std::string::substr(npos)`를 호출해 `St12out_of_range`로 튕기던 버그를 규명·수정했습니다(1비트 ARM64 패치 `0x4bce8: csinv → csel`, 정상 경로 100% 불변).
  - `/system/lib64` 공용 라이브러리 레벨 수정이므로 Galaxy Store 최신 갤러리(`15.9.02.2`) 및 향후 업데이트에서도 영구 유지됩니다(양 기기 실기 JPEG `T` 버튼 0크래시·텍스트 추출/번역/복사 캡슐 표시 시각 검증 완료).
- **4단 화면 재생률 UI &amp; 앱별 주사율 연동 확장 (`SecSettings.apk` · `oneui-sehbt.jar`):**
  - **설정 → 디스플레이 → 부드러운 모션 및 화면 전환**을 **최대(기본 · 165/144Hz 가변) · 최적화(120Hz 가변) · 일반(60Hz) · 고정(30~165/144Hz)** + **앱별 화면 재생률** 4단으로 확장했습니다.
  - `oneui-sehbt.jar` `AppRefreshBridge`가 `최적화(120Hz)` 사용 중에도 앱별 `144/165Hz` 규칙 진입 시 피크 주사율을 자동 상향했다가 홈/타 앱 이탈 시 `120Hz`로 안전 복원하도록 연동했습니다.
- **최근 앱·앱 전환 블러 스터터 및 프레임 페이싱 개선 (`surfaceflinger` · `services.jar`):**
  - `surfaceflinger` `SkiaRenderEngine` GPU 캐시 배수를 `3.5× → 6.0×`(`132.48 MiB`)로 상향하고 `services.jar`에 Qualcomm `BoostFramework.perfHint`(`0x1083`/`0x1081`)를 연동해 고주사율 전환 끊김을 줄였습니다.
- **선명한 화면(Vivid) 화이트밸런스 &amp; 자동 밝기 하향 3000ms 디바운스 복원 (`services.jar`):**
  - `ColorMode=9` 유지 및 자연스러운 화면 무영향 상태에서 선명한 화면 기본 화이트밸런스(`0, 9, 257`)와 자동 밝기 어두워짐 `3000ms` 디바운스를 복원했습니다.
- **144/165Hz 펜 호환성 개선 &amp; `LenovoPenKB v1.0-r32` (`services.jar` · `oneui-sehbt.jar` · `LenovoPenKB.apk`):**
  - `AP600U`/레노버 펜 사용 시 선제적 상한 전용(ceiling-only) `120Hz` 캡과 `LenovoPenKB` 내 `120Hz` 호환 토글을 추가해 평소 `144/165Hz`를 유지하면서 필기 미인식·끊김을 해소했습니다.
- **스피커 Dolby Atmos 저음 튜닝 복원 (`oneui_dax-default.xml`):**
  - 삼성 `3.10.2` 스키마에 맞춘 기종별 스피커 저음 튜닝을 복원했습니다.

#### 기기별 전용 개선
- **`TB322FC` (Y700 4세대):** `oneui_app_pins.sh`에 `v1.17`/`v1.18` 초기화(WIPE) 기기용 1회성 `repair_zui_game_v120()` 보정 훅 추가(기본 `peak_refresh_rate=165.0` 유지 · 사용자 명시 거부 보존).
- **`TB520FU` (YogaPad Pro 12.7):** `ZuiCamera.apk`에 `GalleryBridge`를 정합해 촬영 직후 썸네일 미리보기 탭 시 삼성 갤러리로 정상 연동되도록 수정했습니다(`TB322FC`는 기존 정합 유지).

> **v1.19 → v1.20 · 순정/KSU 공용 원클릭 온라인 Delta OTA 2종 &amp; Prep Tool v1.4.0 (GitHub Release v1.20)**  
> **TB322FC (Y700 4세대):** [v1.19→v1.20 (53.73 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.20/TB322FC_OneUI9_v1.19_to_v1.20_Delta_OTA.zip)<br>
> **TB520FU (YogaPad Pro 12.7):** [v1.19→v1.20 (188.48 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.20/TB520FU_OneUI9_v1.19_to_v1.20_Unified_Delta_OTA.zip)<br>
> **PC 도구:** [OneUI_Prep_Tool_1.4.0.exe (52.34 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.20/OneUI_Prep_Tool_1.4.0.exe)<br>
> `/vendor` · `/odm` · `vendor_boot` · `dtbo` · `vbmeta.img` · `persist` · `/product` 100% 무변조, `TB520FU` `2026-08` 롤백 트랙(`1785888000`) · 양 기종 `Enforcing (permissive_types==['ksu'])` · `strict neverallow +0` · 10분 딥슬립/실사용 소크 · `Play Integrity 3/3 STRONG` · `Widevine L1` 실기 검증 완료.

</details>

<details>
<summary><strong>Release v1.19 (2027-01-02 · Prep Tool v1.4.0)</strong> — Smart View·무선 DeX·세컨드 스크린 Enforcing 복구 · DeX 확장모드 검은 배경화면 수정 · 게임부스터 배터리 절약 오판 롤백 수정 · TB520FU 초기화 카메라 권한 자동 복구 · 원클릭 온라인 OTA 재개 · KSU v3.5.0 양 슬롯 정렬 OTA · Prep Tool v1.4.0</summary>

#### 양 기기 공통
- **Smart View · Miracast · 무선 DeX(UIBC `/dev/uhid` 포함) · 세컨드 스크린 · 삼성 플로우 미러링 Enforcing 완전 복구 (`system_ext_sepolicy.cil`):**
  - `v1.14` 0-Permissive Enforcing 전환 이후 레노버 무변조 `/vendor`에 삼성 순정 `remotedisplay` 정책이 빠져 발생하던 `WFDNetworkSession socket failed (Permission denied)`(연결 시도 후 30초 타임아웃/VPN 오표시) 및 `secmm.wfd.engine` 6.1초 지연 원인을 규명했습니다.
  - 삼성 순정 `SM-X840` 기준 `remotedisplay` 최소 정합 47규칙(`netdomain`, `hal_codec2/omx/allocator/graphics_allocator_client`, `uhid_device`, `audio_prop`/`wifi_prop`, `mediaserver`/`surfaceflinger`/`audioserver`/`mediaswcodec`/`mediametrics`/`hal_graphics_composer` IPC)을 `system_ext_sepolicy.cil`에 반영했습니다(`Permissive 0` · `strict neverallow +0` [`TB322FC 36==36` · `TB520FU 109==109`]).
  - 실기 검증 결과 `secmm.wfd.engine=1` 기동 **`138~276 ms`**(기존 `6,088 ms` 정체 해소), Smart View · 무선 DeX · 유선 C-to-C DeX · 세컨드 스크린(`c2.qti.avc.decoder` HW 디코딩 `8.26 ms` / 0드롭) 모두 기능 AVC **0건**으로 정상 작동합니다.
- **DeX 확장모드 배경화면 변경 시 검은화면으로 표시되는 버그 수정 (`system_ext_file_contexts` · `system_ext_sepolicy.cil` · `zz_oneui_app_pins.rc`):**
  - `WallpaperManagerService`가 DeX 확장모드 배경화면을 `/data/system/users/0/wallpaper_desktop` · `wallpaper_lock_images/` 경로에 생성할 때 레노버 무변조 `/vendor`에 삼성 순정 `wallpaper_file` file_contexts가 없어 `system_data_file:s0`로 남고, Enforcing 정책이 `SystemUI` `ImageWallpaper`로의 Binder FD 전달을 차단해 검은 화면만 표시되던 원인을 규명했습니다.
  - 삼성 순정 `SM-X840` `vendor_file_contexts`의 `wallpaper_desktop*` / `wallpaper_lock_images(/.*)?` / `wallpaper_sub_display*` / `wallpaper_virtual_display*` 10개 경로를 `system_ext_file_contexts`에 반영하고, 삼성 순정 `wallpaper_file` 5규칙(`installd`, `vold`, `system_app`, `system_server`, `Permissive 0` · `strict neverallow +0`) 및 `post-fs-data` `restorecon`을 추가해 기존 파일까지 부팅 시 자동 라벨 복구되도록 수정했습니다.
- **삼성 게임부스터 배터리 절약 모드 오판 롤백 &amp; 영구 재시도 차단 수정 (`oneui-sehbt.jar`):**
  - 게임 중 성능·균형·배터리 절약 모드를 반복 전환할 때 동적 CPU 주파수 변동(`Arrays.equals(before.limits, after.limits)`)을 실패로 오판해 `FAILED_WRITE_ROLLED_BACK`으로 균형(`walt`)으로 되돌리고, 이후 `failureEpoch`가 초기화되지 않아 `FAILED_REQUEST_WAITING_FOR_CHANGE` 상태로 배터리 절약 재시도가 영구 차단되던 버그를 수정했습니다.
  - 거버너·HAL 리포트 모드 기반 검증(`readAfterWrite`, 쓰기 직후 + 최대 `3×25 ms` 안정화 재조회 및 15초 캐시 무효화)으로 교체하고, 목표 모드 변경 즉시 `failureEpoch`를 초기화하도록 개선했습니다(`20,082` JVM 테스트 PASS + 양 기종 `TB322FC` 2-policy / `TB520FU` 4-policy 13회 연속 3모드 빠른 전환 **0오류** 실기 PASS).
- **순정 카메라(`ZuiCamera`) 초기화(WIPE) 설치 권한 오류 수정 &amp; 기존 기기 자동 복구 (`oneui_app_pins.sh`, 특히 `TB520FU`):**
  - `v1.17`/`v1.18` 초기화(WIPE) 설치한 `TB520FU` 기기에서 설정 UI 권한을 모두 허용해도 `ZuiCamera`(`targetSdk=36`) 실행 시 *"실행에 필요한 권한이 없습니다"* 오류가 뜨던 원인을 규명했습니다(`seed_camera()`의 `NF==2` 조건이 Android 17 `dumpsys package`의 `, flags=[ ... ]` 라인과 일치하지 않아 설정 UI에 숨겨진 구형 `READ/WRITE_EXTERNAL_STORAGE` 권한이 미부여되고, `seed_appop()`도 `default; rejectTime=...` 상태를 건너뛰던 문제).
  - `seed_camera()` 및 `seed_appop()` 파싱 로직을 Android 17 출력 형식에 맞게 수정하고, **이미 `v1.17`/`v1.18`을 초기화 설치한 기기도 `v1.19` OTA 적용 후 첫 부팅 시 ADB 없이 자동 복구**되도록 1회성 훅(`oneui_zui_camera_seed_v119`)을 양 기종에 추가했습니다.
- **원클릭 온라인 Delta OTA 재개 (`v1.18 → v1.19`):**
  - `v1.18` 이상 기기에서는 **설정 → 소프트웨어 업데이트**에서 원클릭 자동 다운로드·SHA-256 검증·설치가 바로 동작합니다(`v1.16`/`v1.17` 사용자는 먼저 `v1.18` 로컬 OTA 1회 적용 후 `v1.19` 온라인 OTA 진행).
- **⚠️ [루팅 유저 필독] `KernelSU-Next v3.5.0` 양 슬롯 정렬 안내 (딱 1회만 적용하면 영구 해결):**
  - `v1.18`에서 1슬롯 전용 `KSU v3.5.0 업그레이드 OTA`로 올린 루팅 유저가 `v1.19` 일반 통합 OTA를 설치하면 반대쪽 슬롯(아직 구 `v3.4.2 / UAPI 5` 커널)으로 전환되면서 KernelSU Next 매니저에 *"커널 버전(5)이 너무 낮습니다"* 경고와 함께 모듈이 잠시 비활성화될 수 있습니다.
  - **해결 방법 (1회 영구 정렬):** `v1.19` 업데이트 완료 후 아래 기종별 **`v1.19_KSU_v3.5.0_Upgrade_OTA.zip` (~2.3 MiB)**을 받아 **로컬 OTA로 1회 추가 설치**하면 반대쪽 슬롯까지 `KSU v3.5.0 (UAPI 7)`으로 맞춰져, **그 이후(`v1.20+`) 모든 OTA에서는 이 문제가 영구적으로 재발하지 않습니다.** *(※ 신규 `v1.18+` 풀펌웨어 설치 유저는 처음부터 양 슬롯 정렬 가능 · 매니저 앱 내 `Direct Install` 절대 금지!)*

#### PC 도구 (`OneUI_Prep_Tool v1.4.0`)
- **EDL 쓰기 전 80개 파일(`16.19 GiB`) SHA-256 검증 고속화 &amp; 실시간 진행률 바:**
  - 기존에 진행 표시 없이 10분 이상 멈춰 보이던 문제를 해결해 Windows `FILE_FLAG_SEQUENTIAL_SCAN` 단일 잠금 핸들 해싱으로 전환하고, **실시간 진행률 바(0~100%) + `GiB (%, MB/s)` 진행 로그** 및 `<15 MB/s` 저속 I/O 시 백신(알약/Defender)·OneDrive 실시간 감시 안내 경고를 추가했습니다.
- **백업·복원 전 구간 실시간 진행률 바(0~100%) &amp; 숫자 `%` 표기 완비 (`575` 자동 테스트):**
  - 풀 백업(ADB 수집·7-Zip 압축·`7z t -bsp1` 아카이브 무결성 검증·`.7z` SHA-256), 풀 복원(복원 전 사전 SHA-256/TAR 검사·7-Zip 해제·전송·복원), 기본 백업/복원까지 **멈춤 없는 결정적 0~100% 진행률 바와 우측 `%` 숫자 표시**를 모든 단계에 적용했습니다.

> **v1.18 → v1.19 · 순정/KSU 공용 원클릭 온라인 Delta OTA 2종 &amp; 루팅 유저 양 슬롯 정렬용 KSU v3.5.0 OTA 2종 &amp; Prep Tool v1.4.0 (GitHub Release v1.19)**  
> **TB322FC (Y700 4세대):** [v1.18→v1.19 (0.17 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.19/TB322FC_OneUI9_v1.18_to_v1.19_Delta_OTA.zip) · [v1.19 KSU v3.5.0 양슬롯 정렬 (2.29 MiB · 루팅전용)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.19/TB322FC_OneUI9_v1.19_KSU_v3.5.0_Upgrade_OTA.zip)<br>
> **TB520FU (YogaPad Pro 12.7):** [v1.18→v1.19 (0.23 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.19/TB520FU_OneUI9_v1.18_to_v1.19_Unified_Delta_OTA.zip) · [v1.19 KSU v3.5.0 양슬롯 정렬 (2.30 MiB · 루팅전용)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.19/TB520FU_OneUI9_v1.19_KSU_v3.5.0_Upgrade_OTA.zip)<br>
> **PC 도구:** [OneUI_Prep_Tool_1.4.0.exe (52.34 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.19/OneUI_Prep_Tool_1.4.0.exe)<br>
> `/vendor` · `/odm` · `vendor_boot` · `dtbo` · `vbmeta.img` · `persist` 및 `TB322FC` `/product` 100% 무변조, `TB520FU` `2026-08` 롤백 트랙(`1785888000`) · 양 기종 `ota_downloads/` 실경로 Enforcing OTA E2E (AVC 0) · `Enforcing (permissive_types==['ksu'])` · `Play Integrity 3/3 STRONG` · `Widevine L1` 실기 검증 완료.

</details>

<details>
<summary><strong>Release v1.18 (2027-01-01 · 필수 핫픽스)</strong> — 온라인 OTA 코드 9(FUSE-BPF SELinux) 영구 수정 · v1.16/v1.17 공용 로컬 델타 OTA · KernelSU-Next v3.5.0(33808) 풀펌웨어 내장 &amp; 기존 루팅 유저 선택 업그레이드 OTA</summary>

#### 양 기기 공통
- **온라인 OTA '페이로드 읽기/전송 오류 (코드 9)' 영구 해결 (`system_ext_sepolicy.cil`):**
  - `v1.16`·`v1.17`에서 온라인 OTA 다운로드 완료 직후 `ErrorCode::kDownloadTransferError (9)`로 실패하던 원인을 실기 캡처로 규명했습니다. Android 17 FUSE-BPF 패스스루 환경에서 설정 앱 캐시(`Android/data/com.android.settings/cache/ota_downloads`)의 하부 `dm-71` 파일(`media_rw_data_file`) 읽기가 `update_engine` Enforcing 정책에 차단되던 문제였습니다.
  - 최소 권한 `(allow update_engine media_rw_data_file (file (read getattr)))`만 추가해 `Permissive 0` · `strict neverallow +0` (`TB322FC 36==36` · `TB520FU 109==109`)을 유지하면서 양 기종 `ota_downloads/` 실경로 E2E(`0% → 100% ErrorCode::kSuccess`, `media_rw_data_file` AVC **0건**)를 완료했습니다.
- **[v1.16 · v1.17 사용자 필독] 이번 `v1.18`에 한해 로컬 OTA로 1회 업데이트하세요:**
  - 구버전(`v1.16`·`v1.17`) 기기는 정책 업데이트 전이므로 이번 `v1.18`만 **수동 로컬 OTA(설정 → 소프트웨어 업데이트 → 로컬 업데이트 파일 선택)**로 1회 설치해야 합니다. `v1.18` 적용 완료 후 다음 버전(`v1.19+`)부터는 원클릭 온라인 OTA가 정상 동작합니다.
  - `v1.16 → v1.18` 통합 델타에는 `v1.17`의 모든 개선(BT SW SSC/오프로드/듀얼오디오, 삼성 게임부스터↔레노버 HAL 연동, 아바타 카메라, 화면 녹화 셀카 PIP, 전수 감사 100+)이 함께 포함됩니다.
- **KernelSU-Next `v3.5.0 (33808)` 공식 지원 (신규 풀펌웨어 기본 내장 · 기존 루팅 유저 선택 업그레이드):**
  - 신규 EDL 설치용 `v1.18` 풀펌웨어는 Method A AVB 서명 `KernelSU-Next v3.5.0`을 기본 내장합니다(`OneUI_Prep_Tool v1.3.9` 그대로 사용 가능).
  - 기존 루팅 사용자는 **현재 `v3.4.2`를 그대로 유지**해도 되고, `v3.5.0`으로 업그레이드하려면 **`v1.18` 로컬 OTA 완료 후 아래 전용 KSU v3.5.0 업그레이드 OTA (~2.3 MiB, 이번 한정 GitHub 직접 다운로드)를 1회 추가 로컬 플래싱**하세요.
  - **⚠️ `v3.5.0` 업그레이드 직후 필수 절차 (`UAPI 5 → 7` 변경):** 재부팅 직후 UAPI 변경으로 모듈이 잠시 보류됩니다. **구버전 스푸핑 매니저 삭제 → 공식 `KernelSU Next v3.5.0` 매니저 APK 설치 및 1회 실행(`/data/adb/ksud` 자동 갱신) → 1회 재부팅**하면 기존 모듈과 `Play Integrity 3/3 STRONG`이 그대로 복원됩니다. *(※ 매니저 앱 내 `Direct Install` 절대 금지 — `Verified Boot Green` 손상)*

> **v1.18 · 순정/KSU 공용 로컬 Delta OTA 4종 &amp; 루팅 전용 KSU v3.5.0 업그레이드 OTA 2종 (GitHub Release v1.18 직접 다운로드)**  
> **TB322FC (Y700 4세대):** [v1.16→v1.18 (167.19 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB322FC_OneUI9_v1.16_to_v1.18_Delta_OTA.zip) · [v1.17→v1.18 (0.24 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB322FC_OneUI9_v1.17_to_v1.18_Delta_OTA.zip) · [KSU v3.5.0 업그레이드 (2.29 MiB · 루팅전용)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB322FC_OneUI9_v1.18_KSU_v3.5.0_Upgrade_OTA.zip)<br>
> **TB520FU (YogaPad Pro 12.7):** [v1.16→v1.18 (164.21 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB520FU_OneUI9_v1.16_to_v1.18_Unified_Delta_OTA.zip) · [v1.17→v1.18 (0.16 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB520FU_OneUI9_v1.17_to_v1.18_Unified_Delta_OTA.zip) · [KSU v3.5.0 업그레이드 (2.30 MiB · 루팅전용)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB520FU_OneUI9_v1.18_KSU_v3.5.0_Upgrade_OTA.zip)<br>
> `/vendor` · `/odm` · `vendor_boot` · `dtbo` · `vbmeta.img` · `persist` 및 `TB322FC` `/product` 100% 무변조, `TB520FU` `2026-08` 롤백 트랙(`1785888000`) · 양 기종 `Enforcing (permissive_types==['ksu'])` · `Play Integrity 3/3 STRONG` · `Widevine L1` 실기 검증 완료.

</details>

<details>
<summary><strong>Release v1.17 (2027-01-01 · Prep Tool v1.3.9)</strong> — 블루투스 SW SSC 48kHz/24-bit 해금 &amp; AAC/LDAC 오프로드·듀얼오디오 수정 · 삼성 게임부스터 성능/균형/배터리절약 ↔ 레노버 성능 HAL 양 기종 연동 · 갤럭시 아바타 카메라 &amp; 화면녹화 셀카 PIP · 전수 감사 100+ 안정화 · Prep Tool v1.3.9</summary>

#### 양 기기 공통
- **블루투스 오디오 R4 전면 개선 (`oneui_Bluetooth_v13.apk` · `oneui_libbluetooth_jni_v14.so`):**
  - `v1.14` Enforcing 전환 이후 `bluetooth` 도메인의 `vendor_default_prop` 읽기가 차단되어 AAC/LDAC 하드웨어 오프로드가 무음 폴백되던 숨겨진 P0 회귀를 `bluetooth_prop`(`persist.bluetooth.samsung.a2dp_offload.cap`) 전환으로 근본 수정했습니다.
  - 갤럭시 버즈 등 삼성 이어폰 단독 연결 시 **소프트웨어 SSC (`48kHz/24-bit`)**를 정식 지원하며, 듀얼 오디오·기기 전환 시 QTI AIDL `AudioStreamOutSink`에서 `-38` 빨리감기 오류를 유발하던 1초 재시작 락아웃을 제거했습니다(버즈4 프로 SW SSC · Shokz AAC HW 오프로드 · LDAC 96kHz/32-bit/990kbps HW 오프로드 · 듀얼 오디오 SW SBC 동시 재생 및 일시정지 후 SSC 자동 복귀 실기 검증 완료).
- **삼성 게임부스터 성능 / 균형 / 배터리 절약 ↔ 레노버 순정 성능 HAL 양 기종 실시간 연동 (`oneui-sehbt.jar` + SELinux):**
  - 기존에 FPS·해상도 조절만 동작하고 성능/균형/배터리 절약 프리셋이 무동작이던 문제를 해결했습니다. 삼성 공식 `gamemanager` Binder(`TX #1`/`#16`) 및 `GOS IPM`의 `Settings.Secure.allow_more_heat_value`를 750 ms 주기로 감지해 레노버 `IPerformance/default` CPU 거버너와 `QTI Perf2` GPU 클럭 상한에 즉시 연동합니다(전체 설정 및 게임별 개별 맞춤 설정 모두 지원, 게임 종료·홈 복귀·화면 꺼짐 시 `walt` + GPU 상한 해제 자동 원복, 기존 레노버 게임도우미 모드 100% 보존).
  - **`TB322FC` (`policy 0/6`):** 성능(`performance` · `1100 MHz`) · 균형(`walt` · `900 MHz`) · 배터리 절약(`conservative` · `607 MHz`).
  - **`TB520FU` (`policy 0/2/5/7`):** 성능(`performance` · `903 MHz`) · 균형(`walt` · `720 MHz`) · 배터리 절약(`conservative` · `500 MHz`).
- **갤럭시 아바타 카메라 (`AREmoji`) &amp; 화면 녹화 셀프 동영상 PIP 지원:**
  - `AREmoji.apk`에 표준 Camera2 (`PRIVATE-34`/`JPEG-256`/`YUV-35`) 폴백 및 null 가드를 추가하고 구형 OAT를 제거해 양 기종에서 크래시 없는 라이브 프리뷰·마스크 촬영을 복구했습니다.
  - `floating_feature.xml`에서 `-pip` 제한을 제거해 `SmartCapture.apk` 무변조 상태(갤럭시 스토어 최신 업데이트 포함)로 화면 녹화 `셀프 동영상 크기` PIP 옵션을 정식 활성화했습니다.
- **전수 감사 기반 코어·앱·시스템 대규모 안정화 &amp; 경량화:**
  - **OTA &amp; 설정 (`SecSettings` 21건 · `oneui_app_pins.sh`):** 온라인/로컬 OTA 안정화, 원자적 KSU OTA 가드 자동 2단 재부팅 복원(양 기종 `63.3s`/`87.8s` Wi-Fi ADB 자동 복구 실증), BT APEX 마운트 검증 롤백, 부팅 시 `ro.oneui.hw_region` 자동 발행.
  - **핵심 JAR 8종 (35건) &amp; 시스템 APK 4종 (16건) &amp; `oneui-sehbt` (19건):** `framework`/`services`/`semwifi-service`/`FabricCryptoLib`/`QPerformance`/`UxPerformance` 메모리·딥슬립·레이스 정리, `SystemUI`(DeX 재연결 고유 ID 수정 포함)/`TouchWizHome_2017`/`SmartManager_v5` 보강, `LenovoPenKB 1.0-r31` 업데이트, `oneui-sehbt` `O01~O19` + `--verify-bypass` 진단 추가.
  - **SELinux 정합화 &amp; 잔재 정리:** 양 기종 중복 규칙 정리(`-48`/`-54`건) 및 `strict neverallow +0` (`TB322FC 36==36` · `TB520FU 109==109`), `PERMISSIVE=0` 유지; 미사용 레거시/MTK 17개 파일(`5.05 MiB`) 안전 정리.

#### YogaPad Pro 12.7 전용 (`TB520FU`)
- **`vbmeta` raw `dd` 슬롯 덮어쓰기 및 SELinux 쓰기 권한 완전 제거:** 부팅 시 `vbmeta` 블록을 직접 덮어쓰던 위험 경로를 제거하고 읽기 전용 `sys.oneui.slot_sync_status` 검증으로 전환했습니다.
- **Qualcomm `pineapple.api34` GPU 드라이버 정식 지정 (`/product/etc/build.prop`):** `ro.gfx.driver.1=com.qualcomm.qti.gpudrivers.pineapple.api34`를 정식 반영했습니다.
- **레노버 순정 성능 HAL 해금:** Treble 34.0 neverallow를 100% 준수하는 AIDL V1 해시 + 4정책 토폴로지 검증으로 `TB520FU`에서도 삼성 게임부스터 CPU/GPU 제어가 정식 동작합니다.

#### PC 도구 (`OneUI_Prep_Tool v1.3.9`)
- **`TB520FU` 하드웨어 리전(`PRC`/`ROW`) 정밀 판별 &amp; 안전 게이트:** 순정 ZUI/ZUX 및 One UI 9 v1.17(`ro.oneui.hw_region`)에서 기기 트리 `region_country`를 자동 대조하며, 충돌·미확정 시 기존 선택을 해제하고 출시 지역 직접 확인 체크 전까지 플래싱을 차단합니다.
- **Windows USB 3.0 속도 감지 &amp; 백업/복원 원자적 안전성 강화:** 일반 셸로 USB 속도를 읽지 못할 때 Windows USB 허브·시리얼 대조 감지(`windows_usb.py`, Basic Mode 루트 무요청)를 지원하고, 저장소 복원 전 `/data/local/tmp` 여유 공간(`1.2× + 2 GiB`)·원격 SHA-256 스테이징 검증, 7-Zip 부분 아카이브 테스트·해시 후 원자적 교체, FCM 전용 복구 제외 필터 및 실패 마커 보존을 적용했습니다.
- **EDL·롤백·진단·UI 전수 감사 안정화 (`564` 자동 테스트):** GPT 범위·`userdata`/`vbmeta_system` 중첩 쓰기 차단, 롤백 `SAFE`(실측 vs SPL 추정)/`SPL ↑`/`HIGH` 판정 세분화, KSU 다운로드 오리진·리다이렉트·서명 핀 검증, 로그 비밀값 마스킹, 작업 중 창 닫기 보호·`Stop` 버튼 우선 노출 및 `사용방법_필독.txt` 전면 최신화를 반영했습니다.

> **v1.16 → v1.17 · 순정/KSU 공용 단일 Delta OTA &amp; Prep Tool v1.3.9 (GitHub Releases 원클릭 지원)**  
> [TB322FC 167.18 MiB](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.17/TB322FC_OneUI9_v1.16_to_v1.17_Delta_OTA.zip) · [TB520FU 164.16 MiB](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.17/TB520FU_OneUI9_v1.16_to_v1.17_Unified_Delta_OTA.zip) · [Prep Tool v1.3.9 (52.02 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.17/OneUI_Prep_Tool_1.3.9.exe)<br>
> `/vendor` · `/odm` · `vendor_boot` · `dtbo` · `vbmeta.img` · `persist` 및 `TB322FC` `/product` 100% 무변조, `TB520FU`의 `2026-08` 롤백 트랙(`1785888000`)과 양 기종 `Play Integrity 3/3 STRONG` + `기기가 인증됨` + `Widevine L1`을 유지합니다.

</details>

<details>
<summary><strong>Release v1.16 (2026-12-31)</strong> — 원클릭 온라인 Delta OTA &amp; 주기적 알림 · 로컬 OTA DeadSystemException 수정 · 서클 투 서치 스크롤 번역 복구 · 삼성 공유 캘린더 1044 해결 · Qualcomm QPerformance 앱 실행 부스트 복구</summary>

#### 양 기기 공통
- **로컬 OTA `applyPayload` `DeadSystemException` 근본 수정 (`SecSettings`):** `v1.14+` Enforcing 환경에서 다운로드·최근 항목·삼성 내 파일·외장 microSD·USB OTG 등 `content://` URI로 OTA 파일을 선택할 때 `MediaProvider` FD(`media_rw_data_file`)가 `update_engine`에 거부되어 발생하던 `android.os.DeadSystemException`을 근본 해결했습니다(FUSE 경로 재매핑 및 안전한 캐시 스테이징, SELinux 완화 없음).
- **GitHub Releases 원클릭 온라인 Delta OTA &amp; 주기적 업데이트 알림 &amp; One UI 9 UI 전면 재설계 (`SecSettings`):**
  - 브라우저를 거치지 않고 설정 → 소프트웨어 업데이트에서 **최신 버전 확인 → 이어받기·SHA-256 무결성 검증 자동 다운로드 → 원클릭 설치**까지 한 번에 완료할 수 있습니다(기존 수동 로컬 `.zip` 선택 설치 100% 유지).
  - **주기적 백그라운드 알림:** 매일 / 3일마다(기본) / 7일마다 / 끄기 설정 및 Wi-Fi 전용 옵션을 지원하며, Doze·배터리 친화적 `JobScheduler` + `ETag (HTTP 304)`로 대기 전력 소모를 차단했습니다.
  - **GitHub 스팸 방지 &amp; UX 재설계:** 수동 확인 60초 쿨다운, `429/403/503` `Retry-After` 지수 백오프, `OneUI Prep Tool` 새 버전 출시 시에만 조건부 안내, 화면 정중앙 스크롤 카드 및 원클릭 풀스크린 업데이트 화면으로 8.8"·12.7" 전 해상도에서 깔끔하게 표시됩니다.
- **삼성 캘린더 공유 캘린더 생성·초대 오류(`1044 ERROR_NO_EXIST_THUMBNAIL_FOLDER`) 해결:** Enforcing 환경에서 `Samsung Experience Service`가 `/data/sec/sems`에 접근하지 못해 발생하던 네트워크 오류 표기(`AccessDeniedException`)를 해결했습니다. 부팅 시 `/data/sec`(`0711`) 및 동적 UID 기반 `/data/sec/sems`(`0700`)를 자동 프로비저닝합니다(Permissive `0개` · 추가 neverallow `0건` 유지).
- **Qualcomm `QPerformance`/`UxPerformance` 앱 실행 부스트 복구 (안전 가드 적용):**
  - 삼성 퀄컴 순정 One UI 9(`SM-X710`·`SM-F976N`)과 레노버 순정 펌웨어(`TB322FC`·`TB520FU`) 비교 감사를 바탕으로 누락되었던 레노버 순정 QTI 성능 브리지 10종 + `bootclasspath.pb`를 정식 복원했습니다.
  - 동시에 무제한(`0 ms`) 락 누수 위험이 있는 `ssrm.jar` 3메서드(`setLauncherPromotion`, `triggerTopAppTaskBoost`, `triggerAnimationBoostQC`)를 정밀 가드해, 삼성 `ActivityManagerPerformance`의 **2초 유한 앱 실행 부스트(`sched_per_task_boost`)**만 안전하게 활성화했습니다(`TB322FC` 실측 콜드 실행 중앙값 `-19.8%` · 평균 `-28.9%` · 설정 `-42.1%`, 락 누수/대기 전력 증가/클라이언트 AVC `0건`).
- **서클 투 서치 '스크롤 및 번역' 복구 (`framework.jar`):** `OneUiSamsungIdentity`의 레노버 신원 적용 대상을 `com.google.android.gms.unstable` 단독으로 축소해, **Play Integrity `3/3 STRONG` + Play 프로텍트 `기기가 인증됨`**은 그대로 유지하면서 GMS Heterodyne이 삼성 `SM-X840`/`SM-X940` 기준 기능 플래그를 수신하도록 개선했습니다(차단 플래그 `45716363=false` 해소 → 실시간 `스크롤 및 번역` 정상 복구; 기존 버전에서 OTA 업그레이드 후 버튼이 바로 안 보이면 Google 앱 강제 종료 후 재실행 또는 1회 재부팅 시 즉시 반영).

> **v1.15 → v1.16 · 순정/KSU 공용 단일 Delta OTA (GitHub Releases 원클릭 지원)**  
> TB322FC `51.87 MiB` · TB520FU `52.45 MiB`  
> `/product` · `/vendor` · `/odm` · `services.jar` · `SystemUI` · `TouchWizHome_2017` · `SmartManager_v5` · `knoxsdk.jar` · `LenovoPenKB` 및 `TB520FU`의 `2026-08` 롤백 트랙을 유지합니다.

</details>

<details>
<summary><strong>Release v1.15 (2026-12-31)</strong> — 초기화 64 GB 고정·블루투스·게임 부스터 0%·NTFS Enforcing 수정 · 화면 끄기 백라이트 동시 감광 · Dolby DAP 2.4.0 복구 · 블투 키보드 오른쪽 Alt 한/영 전환</summary>

#### 양 기기 공통
- **초기화(WIPE) 첫 부팅 내장 저장소 64 GB 고정 해결:** `v1.14` Enforcing 전환 후 `vold`의 `/system/bin/resize.f2fs` 심볼릭 링크 읽기가 차단되어 초기화 설치 시 256/512 GB 모델이 64 GB로 고정되던 문제를 해결했습니다(`vold → resize_exec lnk_file`).
- **Enforcing 블루투스 크래시 수정 & 삼성 순정 SELinux 정책 전수 보강:** `/data/log/bt` 접근 거부로 발생하던 블루투스 크래시를 해결하고, 삼성 순정 `vendor_sepolicy.cil` 대조 전수 감사를 통해 스토리지·외장 메모리·`/data/log`·오디오/카메라·Android 17 `*_36` 도메인 규칙을 일괄 보강했습니다(Permissive 도메인 `0개` · 추가 neverallow `0건` 유지).
- **삼성 게임 부스터 FPS·CPU·GPU·RAM `0` 표기 해결:** Enforcing 전환 후 `GameTools_Dream`(`platform_app`)의 GPU(`vendor_sysfs_kgsl`)·CPU(`/proc/stat`) 읽기가 차단되며 빈 GPU 리스트 평균 `NaN` 예외로 4대 지표 전체가 `0`으로 동결되던 문제를 해결했습니다. 아울러 `/sys/kernel/gpu`(`sysfs_gpu`), `perfmond`·`perfsdkserver` 전용 소켓 라벨 및 `GOS` 센서 프로퍼티 권한을 완비해 4대 지표 실시간 표시를 복구했습니다.
- **화면 끄기 백라이트 잔광 개선 (`services.jar` `DisplayPowerState$4`):** 화면을 끌 때 320 ms `ColorFade` 동안 LCD 백라이트가 밝게 유지된 뒤 뚝 꺼지던 현상을 개선해, 내장 디스플레이(`Display 0`)에 한해 페이드와 동기화되어 백라이트가 부드럽게 함께 감광되도록 수정했습니다(빠른 화면 끄기 취소 시 패널 재전원 사이클 `0/5` 유지, 두 번 눌러 켜기·외장 DeX 무영향).
- **삼성 Dolby Atmos DAP 2.4.0 & Spatializer DSP 정상화 (`libswdap_legacy.so` · `libswspatializer_legacy.so`):** 기기 판정 불일치로 프로필 변경 시 음색·EQ·서라운드 처리가 우회되던 문제를 ARM64 BTI 안전 최소 패치(8바이트)로 해결해 스피커·USB 헤드셋 모두에서 실제 Dolby 2.4.0 음장 효과가 적용되도록 복구했습니다.
- **블루투스 키보드 오른쪽 Alt 한/영 전환 지원 (`ro.csc.country_code=KOREA`):** 기본 삼성 키보드 환경에서 블루투스 키보드 연결 시 오른쪽 Alt 키로 한/영 전환이 동작하도록 국가 코드를 정합화했습니다.
- **외장 저장소 NTFS Enforcing 완전 지원:** `TB322FC` 외장 microSD NTFS의 `/system/bin/fsck.ntfs` SELinux 라벨(`fsck_exec`)을 교정해 Enforcing 환경에서도 정상 인식·마운트되도록 수정했습니다.

#### YogaPad Pro 12.7 전용 (`TB520FU`)
- **USB-C OTG NTFS 정식 지원:** `TB520FU`에도 Enforcing 호환 NTFS 바이너리·라이브러리(`vold`, `fsck.ntfs`, `mount.ntfs`, `mkfs.ntfs`, `libfuse-lite.so`, `libntfs-3g.so`)를 정식 탑재해 USB-C OTG NTFS 저장장치를 지원합니다.
- **미디어 코덱 XML SELinux 라벨 교정 (`oneui_media_codecs_pineapple_vendor.xml`):** 바인드 마운트 원본 파일의 라벨을 `system_file` → `vendor_configs_file`로 교정해 Enforcing 환경에서 하드웨어 코덱 서비스가 안전하게 읽도록 보강했습니다.

> **v1.14 → v1.15 · 순정/KSU 공용 단일 Delta OTA**  
> TB322FC `11.63 MiB` · TB520FU `12.23 MiB`  
> `/product` · `/vendor` · `/odm` · `framework.jar` · `SecSettings` · `SystemUI` · `TouchWizHome_2017` · `SmartManager_v5` · `knoxsdk.jar` · `LenovoPenKB` 및 `TB520FU`의 `2026-08` 롤백 트랙을 유지합니다.

</details>

<details>
<summary><strong>Release v1.14 (2026-12-30 · Prep Tool v1.3.8)</strong> — SELinux Enforcing 전면 적용 · 16 GB 모델 RAM Plus 표기 오류 수정 · 홈 화면 복귀 아이콘 겹침 수정 · Prep Tool v1.3.8 (TB322FC 롤백 0 초기화)</summary>

#### 양 기기 공통
- **진짜 0-Permissive SELinux Enforcing 전면 적용:** 기기 온디바이스 `secilc` 컴파일 정책으로 전환하고 Android 17의 `platform_app_all`·`priv_app_all` 규칙을 반영했습니다. Permissive 도메인 `0개`, 엄격 검사 추가 neverallow `0건`, 라벨 없는 파일 `0개`를 달성했습니다.
- **설정 `SE for Android 상태` Enforcing 정상 표시:** 설정 → 소프트웨어 정보의 `SE for Android 상태`가 `Enforcing`(`SEPF_SM-X840_17_0001` / `SEPF_SM-X940_17_0001`)으로 정확히 표시됩니다.
- **Enforcing 환경 KernelSU OTA 보호 가드:** Enforcing 상태에서 OTA 중에만 임시 훅을 자동 설치해 안전 병합·모듈 복원을 수행하고 완료 후 즉시 자가 삭제합니다.
- **16 GB 램 모델 RAM Plus 표기 오류 수정 (`SmartManager_v5` + `oneui-sehbt`):** 기존 12 GB·16 GB 모델 모두 RAM Plus 기능 자체는 정상 작동했으나, 16 GB 물리 램 모델에서 설정 화면이 `12 + ? GB`로 잘못 표기되던 표시 오류를 `/proc/meminfo` 실측 기반으로 교정해 `16 + ? GB (18/20/22/24 GB)`로 정확히 표시되도록 수정했습니다 (12 GB 모델 및 진성 `0 GB` OFF 유지).
- **하단 고정 앱 홈 복귀 애니메이션 아이콘 겹침 해결 (`TouchWizHome_2017` `DockMatch`):** 앱에서 홈으로 나갈 때 원래 자리가 비지 않고 고정 아이콘이 2개로 겹쳐 보이던 현상을 숨김 상태 확인 가드로 해결해 순정과 동일하게 자연스럽게 수렴합니다.

#### PC 도구 (`OneUI_Prep_Tool v1.3.8`)
- **`TB322FC` (Y700 4세대) 잠금 유지 RPMB 롤백 인덱스 0 초기화 정식 지원:** `TB520FU`와 동일하게 추후 상위 보안패치(SPL) 롬 전환 시 롤백 인덱스 차이로 인한 부트루프나 OTA 설치 실패를 예방하기 위해, `polygraphene` TWRP + `lapiSwitch` (`0x0CD0`) 트랜잭션 방식으로 잠금 유지·`NO-WIPE` 호환 롤백 0 초기화 및 원본 GPT·리커버리 자동 복구를 지원합니다.
- **`v1.3.6 → v1.3.8` 단계별 Zen 위자드 & 다크 글래스 UX:** 홈 4카드 단순화, 연결 기기별 펌웨어·백업 라벨 자동 전환, 다크 글래스 7종 액센트 테마, 한/영 전환 및 Windows 11 150% DPI 콤보 팝업 잘림을 개선했습니다.
- **진단·롤백 방어 & 백업 안정화:** 비루팅 `TB520FU` `Fastboot` 읽기 전용 롤백 확인, EDL 0바이트 사전 차단 가드, Full Mode 백업 LAN TCP 최우선(USB 2.0 허브 단절 방지) 및 30일 자동 순환 세션 로그를 추가했습니다.
- **EDL 쓰기 전 중요 파티션 자동 `.7z` 백업:** Prep Tool은 중요 파티션(`persist`·`devinfo`·`proinfo`·`spunvm` 등 18종)을 절대 수정하지 않지만, 혹시 모를 위험에 대비해 EDL 플래싱 직전 읽기 전용으로 백업 후 약 1 MB 수준으로 압축해 영구 저장합니다(이미 백업된 기기는 자동 생략).
- **전면 코드 감사 P0/P1 28건 수정:** 복원/설치 확인 중 기기 변경 차단, 홈 런처/앱 데이터 스테이징 원자적 복원, 저장소 전용 백업 격리, 7-Zip 파이프 데드락 방지 등 (`355/355` 자동 테스트 통과).

> **v1.13 → v1.14 · 순정/KSU 공용 단일 Delta OTA**  
> TB322FC `27.94 MiB` · TB520FU `27.95 MiB`  
> `/product` · `/vendor` · `/odm` · `framework.jar` · `services.jar` · `SecSettings` · `SystemUI` · `knoxsdk.jar` · `LenovoPenKB` 및 `TB520FU`의 `2026-08` 롤백 트랙을 유지합니다.

</details>

<details>
<summary><strong>Release v1.13 (2026-12-28 · Prep Tool v1.3.6)</strong> — 네이티브 무선 DeX 정식 지원(3모드 공존) · 스마트뷰/무선 DeX 재연결 복구 · 빈 데스크톱 1/2+ 잔존 완전 제거 · TB322FC WFD SM8750P 14.68 Mbps 복구 · 시스템 사운드 볼륨 재조정</summary>

#### 양 기기 공통 (`/system` + `/system_ext` 최소 침습 · `/product`·`/vendor`·`/odm`·`framework.jar`·`knoxsdk.jar`·`LenovoPenKB`·`persist` 100% 무변조)
- **스마트뷰 · 무선 DeX 화면 꺼짐/끊김 후 재연결 불가 문제 영구 해결 (`services.jar` `WfdRecovery`):**
  - 스마트뷰 또는 무선 DeX 연결 중 화면 꺼짐·세션 단절 후 P2P 그룹이 고착되어 이후 재연결이 되지 않던 문제를 해결했습니다. `WifiDisplayController`에 안전한 상태 검증 기반 `WfdRecovery`를 추가해 실제 P2P 그룹 형성 실패 시에만 고장난 영구 P2P 그룹을 자동 정리하므로, 화면 꺼짐·연결 해제 후에도 안정적으로 반복 재연결됩니다 (`62/62` JVM 단위 테스트 + 양 기기 실기 검증).
- **네이티브 무선 DeX 정식 지원 & 3모드 공존 (`SecSettings.apk` + `TouchWizHome_2017.apk`):**
  - **설정 → 기기 간 연결 → 삼성 DeX**에 순정 파란색 **`무선으로 연결하기`** 버튼과 **`빠른 설정창 버튼`** 선택(무선으로 디스플레이에 연결 / 데스크톱 작업 공간으로 전환)을 정식 노출했습니다 (`ExternalDisplayUtils` 1줄 DP 게이트 해제).
  - 퀵패널 `DeX` 타일이 무선 연결 모드에서 무선 디스플레이 선택 다이얼로그를 정상 호출하도록 `TouchWizHome_2017.apk` `classes2.dex` 1줄만 최소 패치해 **유선 DP DeX · 무선 DeX · 순정 단독 DeX 3모드**가 충돌 없이 공존합니다 (`classes.dex`·`classes4.dex` 순정 UI 100% 무변조).
- **무선/유선 DeX · 스마트뷰 · 단독 DeX 종료 후 빈 `데스크톱 1/2+` 최근 앱 잔존 버그 완전 해결 (`SystemUI.apk` `classes4.dex`):**
  - ① 외부 디스플레이(무선/유선 DeX·스마트뷰) 연결 시 태블릿 본체(`Display #0`)에 원치 않는 `데스크톱 1`이 자동 생성·활성화되던 태블릿 분기(`DesktopDisplayEventHandler.handlePotentialReconnect`)를 우회했습니다.
  - ② 외부 디스플레이 종료 시 이미 닫힌 `closingTasks` 잔여 항목 때문에 빈 데스크가 보존/재부모화되던 `hasDeskTasks` 버그를 교정해 살아있는 앱이 없을 때 즉시 제거되도록 했습니다.
  - ③ 단독 DeX 진입 후 종료(`exitDefaultDisplayDesktopWindowing` · `exitDesktopModeFromHome`) 시 살아있는 앱이 0개이면 단일 트랜잭션으로 빈 `데스크톱 1`을 즉시 삭제하고, 열어 둔 앱이 1개 이상일 때만 최근 앱 작업 공간 카드를 보존합니다 (`591/591` JVM 테스트 + 양 기기 실기 검증).
- **`TB322FC` (`SM8750P`) WFD 화이트리스트 누락 복구 (`/system/lib64/libremotedisplay_wfd.so` 6바이트):**
  - `TB520FU` (`SM8650`)와 달리 `TB322FC`는 `ro.soc.model=SM8750P`(`P` 접미사) 때문에 삼성 `libremotedisplay_wfd.so`의 HEVC/4K 칩 화이트리스트(`"sm8750"`)에서 탈락해 5GHz 1080p 최대 비트레이트가 `10.49 Mbps`로 제한되고 HEVC·WQHD·4K 경로가 꺼져 있었습니다. 미사용 Exynos 항목(`s5e9925` → `sm8750p`, 6바이트, Unicorn ARM64 `23/23` PASS)을 교체해 **`14.68 Mbps`(+40%)** 및 지원 TV HEVC/WQHD/4K 경로를 정상 복원했습니다 (`TB520FU` `sm8650` 100% 보존).
- **시스템 사운드 볼륨 실사용 재조정 (`/system/etc/situation_audio_policy_volumes_sec.xml`):**
  - `v1.12` 삼성 순정 태블릿 곡선이 실기 체감상 다소 작게 들리던 부분을 실기 청음 기준으로 보정했습니다 (`AUDIO_STREAM_SYSTEM` 스피커 구간만 조정, `s0=0`·비시스템/USB 헤드셋 무변조): **`TB322FC` `+6.5 dB`** · **`TB520FU` `+2.5 dB`**.
- **💡 PC 연결 추천 (`scrcpy` / GUI `escrcpy`):** 단독 모니터나 TV처럼 어쩔 수 없이 무선 DeX·스마트뷰를 써야 하는 환경이 아니라면, **PC에서는 `scrcpy` (GUI 환경을 원하면 `escrcpy`) 사용을 강력히 추천합니다.** Windows 11 Miracast 무선 디스플레이는 프로토콜 한계로 `1920×1080 @ 30fps`에 제한되지만, `scrcpy`/`escrcpy`는 네이티브 고해상도·고비트레이트·고주사율·초저지연으로 훨씬 선명하고 빠릿하게 동작합니다.
- **로컬 OTA & 무사고 업그레이드 안내:** `v1.12` 사용자는 **`v1.12 → v1.13` 단일 Delta OTA (`TB322FC` `96.94 MiB` / `TB520FU` `89.15 MiB`, 순정/KSU 공용)** 1회로 데이터 유지 업그레이드할 수 있습니다 (`oneui_app_pins.sh --ota-post-fs` 1회성 `PackageCacher`/ART 캐시 자동 정리 + 구 `SystemUI/oat` 제거 포함). *(참고: Windows 11 PC에서 매번 연결 허용 팝업이 뜨는 경우 Windows 설정 → 시스템 → 이 PC에 화면 표시 → `이 PC에 화면 표시를 요청`을 `처음 한 번만`으로 변경해 주세요.)*

#### PC 도구 (`OneUI_Prep_Tool v1.3.6`)
- **`OneUI_Prep_Tool v1.3.6` UI/UX 전면 리메이크:** 다크 글래스모픽 디자인(실행 시 7종 랜덤 액센트)과 초보자 시나리오 허브(처음 설치 WIPE / 업데이트 NO-WIPE / 직접 EDL / 개별 도구)를 도입했습니다.
- **스마트 백업·복원 개선:** One UI 홈/퀵패널 자동 판별, `/sdcard` 대용량 폴더 스캔 제외 다이얼로그 및 `Android` 폴더 자동 보호, 설정 영구 저장을 추가했습니다 (`191/191` 자동 테스트 PASS).

</details>

<details>
<summary><strong>Release v1.12 (2026-12-27)</strong> — 선명한 화면 선명도(1~3단계) 색온도 튐·색역 확장 수정 · 삼성 순정 태블릿 시스템 사운드 볼륨 곡선 복원 · Google Play 시스템 업데이트(Mainline) fs-checkpoint 정상화</summary>

#### 양 기기 공통 (`/system` 최소 침습 · `/product`·`/vendor`·`/odm`·`framework.jar`·`SecSettings`·`SystemUI`·`TouchWizHome`·`LenovoPenKB`·`persist` 100% 무변조)
- **디스플레이 `선명한 화면 → 고급 설정 → 선명도(1/2/3단계)` 색온도 튐·색역 확장 버그 근본 해결 (`services.jar`):**
  - 기존에는 레노버 LCD Composer3/QDCM이 `renderIntent=257`만 정의하고 `256`/`258`은 폴백 처리해, 선명도 1·3단계는 `(7, 0)` 따뜻한 색감(6500K 보정), 2단계만 `(7, 257)` 차가운 색감(미보정 원색)으로 색온도가 뒤집히고 예제 이미지의 순수 색역 확장이 동작하지 않았습니다.
  - 선명한 화면 SDR 출력을 전 단계 보정된 **`DISPLAY_P3` `(9, 0)` (`SDM gamut 12 / intent 1`)**으로 일관 고정하고, `ColorMatrixApplier`의 중립 백색 색역 확장 행렬 `E(0/1/2)`(화이트밸런스 행합 `0.999~1.000` 유지)를 합성·`SettingsObserver` 즉시 갱신 및 `자연스러운 화면` 복귀 시 `(0, 0, 301)` 명시 리셋을 적용해 순정 갤럭시처럼 화이트밸런스 변화 없이 1→2→3단계 채도·색역만 자연스럽게 넓어지도록 수정했습니다 (커스텀 RGB 오프셋·편안하게 화면 보기 이중확장 0건 양 기기 실기 검증 완료).
- **시스템 사운드 최소 볼륨 과대 출력 해결 (`libaudiopolicyenginedefault.so` 7바이트 패치 + 삼성 순정 태블릿 XML 복원):**
  - 레노버 `/vendor/etc/`에 삼성 전용 `situation_audio_policy_volumes_sec.xml`이 없어 충전·화면 잠금/해제·터치·키보드 등 시스템 사운드가 `STREAM_SYSTEM` 기본 커브(`-26 dB`)로 과대 재생되던 문제를 해결했습니다.
  - `/vendor` 무변조 원칙을 유지한 채 `libaudiopolicyenginedefault.so`에 **7바이트**(`/vendor/etc → /system/etc` 경로 리다이렉트 + `0x2c1b0` `cbz w21` HIDL XML 기본 `VolumeGroups` 보존)만 패치하고, 기종별 삼성 순정 태블릿 도너 XML(**`TB322FC` = `SM-X840`**, **`TB520FU` = `SM-X940`**)을 `/system/etc/situation_audio_policy_volumes_sec.xml`에 배치했습니다 (`20/20` situation · `48/48` 디바이스 곡선 100% 로드, 일반 볼륨 그룹 `14/14` 바이트 100% 보존, 단계 누락 없음).
- **Google Play 시스템 업데이트(Project Mainline) 재부팅 후 `2026-06-01` 고정 문제 근본 해결 (`/system/bin/apexd` 8바이트 패치):**
  - Java(`services.jar`)는 `LenovoVoldBinder` 어댑터로 정상 번역됐지만, 네이티브 삼성 `/system/bin/apexd`(`BpVold`)가 레노버 `/system/bin/vold`에 삼성 기준 밀린 `IVold` 트랜잭션 번호(`77/67/68/70`)를 직접 호출해 `needsCheckpoint()`가 `Status(-4)`로 실패하며 모든 Mainline 업데이트가 거부(`Cannot install apex session if not in fs-checkpoint mode`)되던 원인을 규명했습니다.
  - `/system/bin/apexd`의 `MOV W1` 4개 명령어(**정확히 8바이트**: `supportsCheckpoint 77→62`, `needsCheckpoint 67→53`, `needsRollback 68→54`, `abortChanges 70→56`)를 레노버 `vold`와 정렬해 **`TB322FC` 및 `TB520FU` 양 기기 실기에서 실제 Google Play 시스템 업데이트(`2026-06-01S+ → 2026-11-01S+`, 4개 트레인 · 25개 APEX 모듈) 정상 설치·활성화** 및 `Verified Boot Green` / `Widevine L1` / `KSU` / Wi-Fi / BT / 크래시 0건을 100% 실증했습니다.
- **로컬 OTA 안내:** `v1.11` 사용자는 **`v1.11 → v1.12` 단일 Delta OTA (`TB322FC` `10.80 MiB` / `TB520FU` `10.80 MiB`, 순정/KSU 공용)** 1회로 데이터 유지 업그레이드할 수 있습니다. *(추가 제보된 유튜브 실시간 채팅/PIP 주사율은 순정 갤럭시 Z 폴드 8 울트라 One UI 9.0과 동일한 순정 동작으로 확인되어 PIP 부드러움 유지를 위해 미수정 종결했습니다.)*

</details>

<details>
<summary><strong>Release v1.11 (2026-12-27 · Prep Tool v1.3.5)</strong> — AP602U 배럴 더블탭(0x0c0601) 정식 지원 · NO-WIPE PackageCacher 1회 자동 정리 · OneUI_Prep_Tool v1.3.5 Windows QUD Sahara HELLO 복구</summary>

#### 양 기기 공통 (`/system` 최소 침습 · `/product`·`/vendor`·`/odm`·`framework.jar`·`services.jar`·`SecSettings`·`SystemUI`·`TouchWizHome`·`persist` 100% 무변조)
- **`AP602U` (`Lenovo Tab Pen Pro 2`) 배럴 정전 더블탭(`0x0c0601` / `pen_double`) 정식 지원 (`LenovoPenKB 1.0-r30`):**
  - 실물 `AP602U`에서 배럴 엄지 부위를 두 번 톡톡 탭하면 스퀴즈(`0x0c0619/20`)·꽁무니(`0x0c0623/24`)와 별개로 `MSC_SCAN 0x0c0601`(`F14=327` / `pen_double`)이 송출됨을 실증하고, `LenovoPenKB 1.0-r30`에서 `AP602U` 설정 화면에 **`배럴 터치 → 배럴 더블탭`** 항목을 정식 노출했습니다.
  - 이제 `AP602U`에서 **스퀴즈 + 배럴 더블탭 + 꽁무니(테일) 3종 제스처를 모두 동시에 설정·사용**할 수 있습니다 (`AP600U`·`AP500U`·`AP501U` 기존 화면·동작 100% 무영향, 영구 서명키 `CN=OneUI9 PenKB Release` 적용). *(참고: 필기 중 `배럴 더블탭`을 사용하려면 펜 설정에서 `에어 리모컨`을 꺼 두세요.)*
- **`NO-WIPE` 업그레이드 `PackageCacher` 1회 자동 무효화 가드 (`oneui_app_pins.sh --ota-post-fs`):**
  - `ro.build.fingerprint`를 유지하는 포팅 구조상 `NO-WIPE` 업그레이드 직후 구 `LenovoPenKB` 매니페스트 캐시가 재사용되는 현상을 방지하기 위해, 부팅 초기(`on post-fs-data`, `PackageManagerService` 시작 전) ROM 버전 변경 시 딱 1회만 `/data/system/package_cache/*/LenovoPenKB-*` 단일 캐시를 안전 정리(심볼릭 링크 차단 가드 포함)하도록 추가했습니다. 비루팅 순정·KernelSU·`NO-WIPE`·`WIPE` 모든 업그레이드 경로에서 100% 정상 동작하며 양 기기 실기 Delta OTA로 검증 완료했습니다.
- **로컬 OTA 안내:** `v1.10` 사용자는 **`v1.10 → v1.11` 단일 Delta OTA(`0.53 MiB`, 순정/KSU 공용)** 1회로 데이터 유지 업그레이드할 수 있습니다. (`v1.9` 이하는 풀 EDL `NO-WIPE` 1회 또는 순차 OTA 적용)

#### PC 도구 (`OneUI_Prep_Tool v1.3.5`)
- **Windows Qualcomm USB 드라이버(`qcwdfser.sys`) `Sahara HELLO 응답 실패` 근본 해결:**
  - 일부 Windows PC/USB 컨트롤러 환경에서 QUD 드라이버가 EDL(`9008`) 초기 `SAHARA_HELLO_REQ` 패킷을 소비·누락해 플래싱이 시작되지 않던 문제를 Qualcomm 공식 QDL PR #246 프로토콜(`HELLO_RSP` 능동 송신 → `CMD_READY` / `SWITCH_MODE(0)` 및 이미 Firehose 상태인 세션 자동 인식·XML 프레임 드레인)으로 근본 해결했습니다.
  - `TB322FC` (`SM8750`) 및 `TB520FU` (`SM8650`) 실기기 읽기 전용 프로브와 113개 자동 회귀 테스트(`113/113 PASS`)를 통과했습니다.

#### 추가 사용자 피드백 실기 감사 결과 (정상 동작 확인)
- **삼성노트 펜 버튼 지우개 세부 옵션(영역 지우개 크기 1~10 / 형광펜만 지우기 / 테이프만 지우기):** 순정 갤럭시 S펜과 동일하게 삼성노트 내부 옵션이 정상 적용됨을 실기 확인했습니다.
- **`TB322FC` (Y704) 양쪽 USB-C 포트(하단/측면) 유선 게임패드 연결:** 하단(짧은 쪽)·측면(긴 쪽) C포트 모두 유선 C-to-C Xbox 게임패드로 정상 인식·작동함을 실기 확인했습니다 (`TB322FC` 듀얼 포트 및 `TB520FU` OTG 무이상).

</details>

<details>
<summary><strong>Release v1.10 (2026-12-26)</strong> — 앱→홈·최근 앱 165/144Hz 풀 주사율 복원 · 손전등 5단계 먹통 크래시 해결 · 게임 볼륨 찢어짐 4B 해결 · 수동 밝기 저조도 정밀화 · Adaptive 3주기 &amp; 60fps 정착 · 시스템음 스테레오 · 펜↔OHO+ 공존 · Wi-Fi QR 복구 · 배터리 실스펙 교정 · USB-C DP/HDMI 외부 모니터 오디오</summary>

#### 양 기기 공통 (`/system` + 정적 RRO 1개 최소 침습 · `/vendor`·`/odm`·`framework.jar`·`SystemUI`·`TouchWizHome`·`SecSettings`·`persist` 100% 무변조)
- **앱→홈 / 최근 앱 제스처 165Hz·144Hz 절반 주사율 저하(82.5Hz / 72Hz) 완전 해결 (`/system/bin/surfaceflinger` 인플레이스 0-cave `High` 전용 패치):**
  - `최적화`·`144Hz`·`165Hz` 모드에서 앱→홈 스와이프·최근 앱 드래그 시 실제 `FrameInterval`이 120Hz 고정(`8.33ms`)보다 못한 **`82.5Hz(12.12ms)` (`TB322FC`) / `72.0Hz(13.89ms)` (`TB520FU`)**로 강제 꺾이던 원인을 규명했습니다. 삼성 One UI 9.0 `/system/bin/surfaceflinger` `RefreshRateSelector::getFrameRateOverrides`에 `FrameRateCategory::High` 상한이 `120.0f`로 하드코딩돼 `165Hz`(0.69) < `82.5Hz`(0.92), `144Hz`(0.60) < `72.0Hz`(0.80)로 감점 처리되며 `system_server`·`SystemUI`·`LiveWallpaper`·`TouchWizHome` 전체에 절반 주사율 오버라이드가 걸리고 있었습니다.
  - `0x382fc0..0x382fe4` 인플레이스 0-cave 패치(`FrameRateCategory::High` 전용 상한 해제, 340만 float32 전수 검증 `Low`/`Normal` 무변조)로 **`TB322FC` 앱→홈 `165.0fps(6.06ms)`**, **`TB520FU` 앱→홈 `144.0fps(6.94ms)`**로 완전 복원했습니다(`Low`/`Normal` 혼합 UID 절전·60fps 영상·유휴 `30Hz` 하강·`TouchWizHome_2017.apk` 삼성 서명 100% 보존).
- **퀵패널 손전등 밝기 조절 시 화면 먹통·손전등 꺼짐 수정 (`/system/bin/cameraserver` 28B 패치):**
  - 순정 삼성(`strengthMaximumLevel = 5`) 기준의 `SystemUI` 5단계 손전등 슬라이더가 레노버 순정 Camera HAL(`strengthMaximumLevel = 4`)에 `torchStrength = 5`를 전송하면 `ILLEGAL_ARGUMENT (-22)` 미처리 예외로 `SystemUI`가 크래시·재시작되던 버그를 해결했습니다.
  - `/system/bin/cameraserver` `AidlDeviceInfo3::turnOnTorchWithStrengthLevel`(`0x19d264` + 기존 `.text` 패딩 `0xd2fc0`)에서 벤더 HAL 호출 직전 `w1 = min(w19, mTorchStrengthMaxLevel)`로 클램프해 1~5단계 전 구간 무크래시(`SystemUI.apk`·`/vendor`·ELF 헤더 무변조)로 정상 동작합니다. *(참고: 레노버 순정 카메라 벤더 HAL 자체의 토치 출력 전류가 고정되어 있어 단계 이동 시 크래시·꺼짐 없이 안정 유지되며, 물리 LED 밝기 변화가 없는 것은 레노버 순정 하드웨어/HAL 사양입니다.)*
- **모든 게임에서 볼륨 슬라이더(퀵패널·OHO+) 조작 시 소리 찢어짐·음 지연 완전 해결 (`/system/lib64/libaudiopolicymanagerdefault.so` 4B 패치):**
  - 유튜브·치지직(`DEEP_BUFFER`, 40 ms)은 정상인데 오투잼 등 모든 저지연 게임(`PRIMARY|FAST`, 4 ms `FastMixer`)에서만 볼륨 드래그 시 소리가 찢어지고 밀리던 원인을 22회 실기 계측으로 특정했습니다. 삼성 Exynos 전용 `checkAndSetGainTableAnalogGain()`이 레노버 QTI HAL에서 100% 거부되는 `volumeDevice`/`volumeIndex`/`volumeStreamType`을 매 미세 볼륨 스텝마다 동기 `setParameters()`로 전송해 `AudioOut_D`를 건당 18 ms씩 정지시키고 있었습니다.
  - `0x0f8c88`에 4바이트 분기(`b 0xf9048`)를 적용해 불필요한 메타데이터 전송만 우회했습니다. 실기 검증 결과 25Hz 연속 스윕 누적 지연 **`+188.6 ms → +0.15 ms` (`TB322FC`) / `0.03 ms` (`TB520FU`)**, `FastMixer` overrun **`392 → 0건`**으로 해소되었으며, 실제 0~150 미세 게인·음소거·Dolby Atmos·BT 듀얼 오디오·통화 음량은 100% 유지됩니다.
- **수동 밝기 저조도(취침 전 0~4%) 급변 해소 (`services.jar` `DisplayDeviceConfig` 256점 지각 곡선):**
  - 선형 슬라이더/DDC와 선형 LCD PWM이 겹쳐 `0→1` 한 칸에 `TB322FC` `+1,600%` (`PWM 1→17/4095`), `TB520FU` `+450%` (`PWM 2→11/2047`)로 급변하던 구간에 **256점 하이브리드 지각 곡선 `g(f) = 0.08·f + 0.92·f²`** 를 원자적·멱등 적용했습니다.
  - `SystemUI`/`SecSettings`/RRO 무변조로 퀵패널·설정·OHO+·서드파티 슬라이더에 일괄 적용되며, 실물 PWM `0~4%`가 **`TB322FC` `[1,2,3,5,7,8,10,12,14,17,19]`**, **`TB520FU` `[2,3,4,5,6,6,7,8,9,11,12]`**로 정교하게 제어됩니다. 자동밝기 물리 휘도(오차 `<0.02 nits`, `NO-WIPE` 무영향), `Dim`/`Default`, 최대 밝기(`4095`/`2047`)를 100% 보존합니다.
- **Adaptive 165Hz/144Hz 3주기 SF 파이프라인 최적화 · 연속 스크롤 1000ms 유지 &amp; 60fps 영상 60Hz 정착 수정 (`/system/bin/surfaceflinger` + `/product/etc/build.prop` + `/system/etc/init/zz_oneui_display.rc`):**
  - **연속 스크롤 끊김 해소 &amp; 60fps 영상 60Hz 정착:** 기존 `set_touch_timer_ms=550ms`는 짧은 읽기 간격(0.6s)마다 LCD 주사율이 `165/144→30→165/144Hz`로 출렁이며 끊김을 유발하고, `mTouchControlTimer=250ms` 역전으로 60fps 영상이 고주사율에 영구 고착되던 문제가 있었습니다. `/product/etc/build.prop`의 **`set_touch_timer_ms=1000ms`**와 `/system/bin/surfaceflinger`(`0x52811c`)의 **`mTouchControlTimer=1200ms`(`mov w8, #0x4b0`)**로 200ms 안전 여유를 확보해 읽기·웹서핑 중 스와이프 끊김을 해소하고, 60fps 영상 `60.0 Hz` 정착 및 유휴 `30.0 Hz` 절전(딥슬립 `0 mAh`)을 모두 완벽히 유지합니다.
  - **기종별 3주기 SF 파이프라인 정렬:** `/vendor` 무변조로 `on post-fs-data`에서 **`TB322FC`(`165Hz`)는 `app=9.50ms / sf=8.00ms` (합계 `17.50ms < 3T=18.18ms`)**, **`TB520FU`(`144Hz`)는 `app=10.33ms / sf=10.00ms` (합계 `20.33ms < 3T=20.83ms`)**로 각 기기 피크 주사율의 3주기(`3T`) 이내에 정밀 정렬해 파이프라인 지연을 1프레임 단축했습니다(`TB322FC` `slow_drag 163.64fps · fast_fling 165.02fps` / `TB520FU` `fast_fling 144.00fps · 2+ 0.00%` 양 기기 실증).
- **설정 → 연결 → Wi-Fi 우측 상단 QR 코드 스캔 버튼 정상화 (`services.jar` `ActivityStarter$Request` 안전 폴백):**
  - 비활성화된 삼성 카메라(`com.sec.android.app.camera`)를 호출해 `ActivityNotFoundException`으로 무반응이던 Wi-Fi QR 스캔 인텐트를 `resolveInfo == null` 및 시스템 UID(`1000`)일 때만 One UI `SecSettings` 자체 내장 Wi-Fi QR 스캐너(`WifiDppEnrolleeActivity`, Camera 0 + ZXing 직접 연결)로 자동 연결하도록 수정했습니다(`SecSettings.apk` 서명 100% 무변조, 일반 앱 실행 오버헤드 0).
- **시스템 소리·알림음 USB 단자 쪽 단일 스피커 출력 수정 (`/system/bin/audioserver` 4B 패치):**
  - `DualSpeakerOutConfig::getMonoMixMode()`(`0xb7c38`)의 폰용 수화기 보호 `mode 3 → mode 0` 수정으로 시스템 소리·알림음도 정상 스테레오 출력되도록 복원했습니다(접근성 스피커 모노 `mode 2`·좌우 밸런스·Dolby Atmos·BT·`Widevine L1` 무영향).
- **펜 4종(`AP602U` 포함) `StylusEraserFilter` ↔ One Hand Operation+ · 접근성 · MultiControl 100% 공존 (`services.jar` 2-슬롯 투명 체이닝):**
  - 기존 `mInputFilter`를 외부 앱 전용으로 100% 순정 보존하고 펜 전용 슬롯 `mOneUiStylusFilter`를 추가해 `외부 필터(F) → 펜 필터(Stylus)` 다운스트림 투명 체이닝(`event.copy()` 격리 + 예외 폴백), 비필기 0-홉 패스트패스, `onUninstalled()` 고착 버그 해소를 구현했습니다.
- **설정 → 태블릿 정보 → 배터리 정보 용량 오표기 수정 (`/product/overlay/OneUiBatteryProfileOverlay.apk`, 무프로세스 정적 RRO):**
  - 기존 탭 S11(`gts11wifixx`) RRO의 `power_profile.xml`(`8400 mAh`)이 그대로 노출되던 문제를 `priority=200` 정적 RRO(`hasCode=false`, 백그라운드 프로세스 0개)로 교정해 **`TB322FC` `7600 mAh` / `TB520FU` `10200 mAh`**(실기 BMS `charge_full_design` 일치)로 정확히 표기되도록 수정했습니다.
- **USB-C DP/HDMI 외부 디스플레이(스피커 내장 모니터) 오디오 출력 지원 (`services.jar` `OneUiQcomDpAudioObserver` + `TB322FC` PAL XML 바인드마운트):**
  - 기존 One UI `WiredAccessoryManager`가 Qualcomm `soc:qcom,msm-ext-disp` DP/HDMI extcon을 감지하지 못하고 `address=""`를 전달해 `AUDIO_DEVICE_OUT_HDMI` 포트가 미연결되며 DeX 설정의 **`연결된 디스플레이에서 소리 재생`** 스위치가 비활성화되던 문제를 해결했습니다.
  - 1초 폴링·루팅 없이 **100% 커널 Netlink `UEventObserver` 이벤트 기반**(`OneUiQcomDpAudioObserver`, `controller=X;stream=Y` 동적 매핑, 미연결 시 CPU/배터리 오버헤드 `0`)으로 구현했고, `TB322FC`는 `/vendor` 무변조로 `PAL_DEVICE_OUT_HDMI` 백엔드(`DISPLAY_PORT-RX-0`) 1줄 보정 XML을 `on early-boot` 바인드마운트했습니다(`TB520FU`는 순정 `DISPLAY_PORT-RX` 일치). 실물 C-to-C DP 모니터(`Acer XB323QK NV`)에서 DeX 설정 ON/OFF 스위치 즉시 활성화 및 모니터 스피커(`DISPLAY_PORT-RX-0`) ↔ 태블릿 내장 스테레오 스피커 실시간 전환·SELinux AVC `0건`을 검증했습니다.
- **로컬 OTA 안내:** `v1.9` 사용자는 `v1.9 → v1.10` 단독 Delta OTA(순정/KSU 공용) 1회로 데이터 유지 업그레이드할 수 있습니다. (`v1.8` 이하는 풀 EDL `NO-WIPE` 1회 또는 순차 OTA 적용)

#### 추가 사용자 피드백 감사 결과 (미적용 안내)
- **`aptX Adaptive` 네이티브 ROM 통합 검토:** `oneui_libbluetooth_jni_v14.so`에 코덱 본체가 부재하고 `GalaxyCodecTools`(MIT) 구현을 네이티브 이식하려면 19개 런타임 C++ 심벌 훅·vtable 합성·HCI VSC 변조가 필요해 `v1.7` 삼성 듀얼 오디오·LDAC·LE Audio·`APK Sig Block 42` 안정성을 훼손하므로 비루팅 네이티브 통합은 미채택했습니다. (양 기종 벤더 ADSP/BT NVM은 무손상이므로 루팅 사용자는 기존처럼 `GalaxyCodecTools`를 선택 사용 가능합니다.)

</details>

<details>
<summary><strong>Release v1.9 (2026-12-25)</strong> — TB520FU 비루팅 Play Integrity persist 의존성 영구 제거 · 편안하게 화면 보기(블루라이트 필터) 네이티브 복원 · TB520FU 실내 자동밝기 Y700 수준 정렬</summary>

#### 양 기기 공통
- **편안하게 화면 보기 (Eye Comfort Shield / 블루라이트 필터) 네이티브 정상화 (`OneUiEyeComfortOverlay.apk`):**
  - 레노버 `/vendor` 무변조 환경에서 삼성 `framework-res.apk` 내 `config_ColorMatrix_RGB_Values*` 10개 색온도 배열이 1항목 스텁(`7000,255,255,255`)으로 남아 색온도가 변하지 않던 문제를 코드 패치 없는 정적 RRO(`/product/overlay/OneUiEyeComfortOverlay.apk`, `priority=100`)로 근본 해결했습니다.
  - 7000K→2300K 전 구간 색온도·강도 슬라이더가 정상 작동하며, 기존 `선명한 화면 고급 설정(RGB)` · `자연스러운 화면` · `Widevine L1` · 자동밝기에 전혀 영향을 주지 않습니다.
- **비루팅 네이티브 Play Integrity 지문 해석 공용 보강 (`framework.jar` `OneUiSamsungIdentity`):**
  - `ro.oneui.vendor.fingerprint` 우선 조회 → 비어 있을 때만 `ro.vendor.build.fingerprint` 폴백 구조로 보강했습니다 (`TB322FC`는 기존 정적 `/vendor/build.prop` 폴백 동작 100% 유지).
- **로컬 OTA 안내:** `v1.8` 사용자는 `v1.8 → v1.9` 단독 Delta OTA(`~15.8 MiB`, 순정/KSU 공용) 1회로 데이터 유지 업그레이드할 수 있습니다. (`v1.7` 이하는 풀 EDL `NO-WIPE` 1회 또는 순차 OTA 적용)

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **비루팅 Play Integrity `persist/fingerprint.txt` 의존성 영구 제거:**
  - 순정 `18.5.10.037`을 한 번도 부팅하지 않은 기기(PixelOS · `17.5.10.096` · 내수 ZUI 출발)에서 `/mnt/vendor/persist/fingerprint.txt` 부재·구버전으로 `BASIC ONLY` / Play 프로텍트 미인증이 발생하던 문제를 `/system/build.prop` 1줄(`ro.oneui.vendor.fingerprint=Lenovo/TB520FU/TB520FU:17/CQ2A.260712.001/ZUI_18.5.10.037_260929_ROW:user/release-keys`)로 영구 해결했습니다 (`/mnt/vendor/persist` 및 `/vendor` 완전 무변조, `ro.vendor.build.fingerprint` 구버전/미존재 상태에서도 `3/3 STRONG` + `기기가 인증됨` 실기 검증 완료).
- **실내 자동밝기 Y700(`TB322FC`) 수준 상향 정렬 (`TB520FUBrightnessV2Overlay.apk` + 첫 부팅 1회 SBS 리셋):**
  - `TB520FU` 실내 자동밝기 곡선(`100/180/400 lux → 145/180/215 nits`, 예: `334 lux` 기준 `141.7 → 205.3 nits`)을 `TB322FC`와 균형 정렬하고, `NO-WIPE` 업그레이드에서도 즉시 반영되도록 첫 부팅 1회성 `cmd display reset-brightness-configuration` 시드를 적용했습니다. 어두운 환경(`0/5 lux → 14/22 nits`), 수동 밝기 구간(`26..255`), 650 nits 패널 상한 및 `2026-08-05` 롤백 트랙은 그대로 유지됩니다.

#### 사용자 피드백 감사·확인 안내 (미적용/사용 안내)
- **Dolby Atmos:** 양 기기(`TB322FC` AIDL / `TB520FU` HIDL) 모두 `v1.8`부터 `libswdap_legacy.so` `DlbDap2Process::process()` DSP가 오디오 믹서에서 실동작(ON↔OFF 및 프로필별 파라미터 전환 확인)하고 있어, `audioserver` `LD_PRELOAD`/벤더 `.so` 복사 방식의 비공식 패치는 안정성·`TB520FU` 비호환 사유로 미채택했습니다.
- **`AP602U` 펜 지우개 전환 관련 안내 (알려진 이슈):** 엄지 더블탭/테일 버튼은 기본값이 지우개가 아니므로 펜 설정에서 지정해야 하며, 스퀴즈 홀드 지우개는 **필기 중 길게 누르기 + 삼성노트 `S펜 버튼으로 지우기` ON + 에어 리모컨 OFF** 조건이 필요합니다. 또한 **One Hand Operation+ · 접근성 · MultiControl 등 외부 입력 필터가 슬롯을 점유·교체하면 지우개 필터가 해제된 뒤 고착되는 버그**가 1차 확인되어, 다음 업데이트(`v1.10`)에서 2-슬롯 투명 체이닝 방식으로 근본 수정할 예정입니다.

</details>

<details>
<summary><strong>Release v1.8 (2026-12-24 · Prep Tool v1.3.4)</strong> — 비루팅 네이티브 Play Integrity 3/3 STRONG & Play 프로텍트 기기 인증 · 보안 폴더/직장 프로필/삼성 헬스/삼성 TV 플러스 · Smart View · Wi-Fi 통계/배터리 SOH/Dolby/안정화 통합</summary>

#### 양 기기 공통
- **비루팅 네이티브 Play Integrity `3/3 STRONG` & Google Play 프로텍트 `기기가 인증됨` 기본 지원:**
  - 별도 루팅, PIF, TrickyStore, AlwaysStrong, 유출 키박스 없이 부트로더 잠금(`Verified Boot Green`) + 각 기기 출고 순정 `StrongBox`만으로 **Play Integrity `BASIC / DEVICE / STRONG (3/3)`**과 **Play 스토어 `기기가 인증됨`**을 기본 통과합니다.
  - `com.google.android.gms` 및 `com.google.android.gms.unstable` 2개 프로세스에만 기기 순정 벤더 지문을 동적 정합하고, 나머지 모든 앱과 시스템 UI는 기존 One UI 모델(`SM-X840` / `SM-X940`)을 그대로 유지합니다. ([적용 원리 기술 참고](https://xoey0814.github.io/OneUI9-Lenovo-Unofficial/?tab=pi&lang=ko))
  - *※ **기존 루팅 우회 모듈 사용자 필수 안내:** `PlayIntegrityFix` · `AlwaysStrong` · `TEESimulator` · `TrickyStore` 등이 활성화돼 있으면 네이티브 경로와 충돌합니다. ① 해당 모듈을 **반드시 비활성화 또는 삭제 후 재부팅** → ② **`Google Play 서비스`와 `Google Play 스토어` 2개 앱 데이터 삭제** → ③ Play 스토어 재실행 후 `기기가 인증됨` 및 Integrity Checker `3/3 STRONG` 통과를 확인하세요. (클린 풀 EDL 설치자는 별도 작업 불필요)*
- **삼성 보안 폴더(`User 150+`) · 직장 프로필 · 삼성 헬스 · 삼성 TV 플러스 네이티브 지원:**
  - 별도 루팅/KnoxPatch 모듈 없이 비루팅 순정 상태에서 **보안 폴더**, **직장 프로필**, **삼성 헬스**, **삼성 TV 플러스**가 정상 작동하며 스토어 앱 업데이트도 그대로 유지됩니다. *(삼성 패스·월렛·자동 차단·보안 Wi-Fi·갤러리 비공개 앨범은 하드웨어 TEE/VaultKeeper/SAK 의존으로 제외)*
- **Smart View (무선 디스플레이 / Miracast) 비-HDCP 호환 지원:**
  - `wlan.wfd.hdcp=disable` 적용으로 Windows 11 무선 디스플레이 등 외부 Miracast 기기와의 Smart View 화면 미러링이 정상 작동합니다 (`Widevine L1` / `HDCP-2.3` DRM 무영향 실측 확인). *(세컨드 스크린은 기존과 동일하게 정상 작동하며, 무선 DeX는 `desktopmode` 구조상 제외되어 `scrcpy` 데스크탑 모드를 권장합니다.)*
- **삼성 Wi-Fi 상태·트래픽 통계 복원 (`semwifi-service.jar`):**
  - Wi-Fi 연결 중 `SemClientModeImpl`이 `DisconnectedState`에 고착되어 분당 ~60회 발생하던 `mSemTrafficStats is null` 오류를 해소하고 정상 연결 상태(`ConnectedState`) 및 트래픽 통계를 복원했습니다.
- **배터리 `SOH`(배터리 수명) 커널 연동 & 예외 로그 정리 (`services.jar`):**
  - 커널 `/sys/class/power_supply/battery/soh` 값을 삼성 배터리 상태(`mSavedBatteryAsoc`, Android 속성 `10`, 삼성 속성 `107`)에 연동하고 미존재 삼성 노드 파싱 예외(`BattUtils` `NumberFormatException`)를 제거했습니다 (기존 80% 충전 보호 및 `TB520FU` 펜 부착 Doze 정상화 100% 유지).
- **잠금 PIN 변경 시 `KmxService` 백그라운드 크래시 억제 & 시스템 로그 정리:**
  - `FabricCryptoLib.jar` 상태 가드로 PIN 설정·변경 시 `KmxService` 백그라운드 크래시를 제거(`KmxService.apk` 서명 무손상)하고, 레노버 `vold` 미지원 F2FS 노드 조회 `Slog.wtf` 및 `HyPer` 미지원 HAL 반복 로그(`HyPerHalVersion is not Exist`)를 정리했습니다.
- **로컬 OTA 안내:** `v1.7` 사용자는 `v1.7 → v1.8` 단독 Delta OTA 1회로 데이터 유지 업그레이드 가능하며, `v1.6` 이하 사용자는 풀 EDL(`NO-WIPE`) 1회 적용을 권장합니다.

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **Dolby Atmos HIDL 정책(`:lazy`) 정렬:** `stage_policy.conf`에 `STAGE_EFFECT_DOLBY_PROXY:lazy`를 적용해 오디오 재생 중 반복 발생하던 `DlbEffectParamParser` / `Invalid data` / `unknown parameter 22` 오류를 0건으로 해소했습니다 (`2026-08-05` 롤백 트랙 · Goodix 측면 지문 · `/odm`·`/vendor`·`vendor_boot`·`dtbo` 무변조 유지).

</details>

<details>
<summary><strong>Release v1.7 (2026-12-23)</strong> — 2계층 OTA 루팅 모듈 자동 보호막 · 삼성 듀얼 오디오 & 블루투스 코덱 완전 해결 · 스타일러스 4종/120Hz VRR 락 · 북커버 프리징 예방 · ART 자동 최적화</summary>

#### 양 기기 공통
- **2계층 `OTA Safe-Merge Guard` (루팅 모듈 자동 보호막 & 재부팅 안내):**
  - OTA 재부팅 직전(`1계층`) 및 새 슬롯 초기 부팅(`2계층`)에서 현재 활성화된 KernelSU 모듈만 일시 비활성화하고, Virtual A/B 병합(`4초대`)이 안전하게 끝난 뒤 **원래 켜져 있던 모듈만 자동 복원 + 1회 자동 재부팅**합니다 (`AlwaysStrong` 등 루팅 모듈에 의한 OTA 부트루프 원천 예방).
  - **※ 안내:** 루팅 모듈이 활성화된 기기는 안전 병합 후 모듈 복원을 위해 **자동으로 1회 더 재부팅(총 2회)**되며, 비루팅 또는 활성 모듈이 없는 기기는 기존과 동일하게 **1회 재부팅**으로 완료됩니다. (`[설정 → 소프트웨어 업데이트]` 완료 화면에도 안내 문구 추가)
- **삼성 듀얼 오디오 & 블루투스 코덱(버즈4 프로 · LDAC · AAC · SBC · LE Audio) 전면 해결:**
  - 삼성 **듀얼 오디오** 2대 동시 재생 시 무음·지지직 노이즈 문제와 **듀얼 ↔ 단독 기기 반복 전환 후 무음·SBC 고착·유튜브 고속 스킵** 현상(`keep_dual_playing` `2→1` 잔류 버그)을 근본 해결했습니다.
  - 부팅 초기(`on load-bpf-programs`)에 AAC VBR 및 QTI 듀얼모드 트랜스포트 충돌 프로퍼티를 정리해 버즈4 프로·샥즈·LDAC 스피커 단독/듀얼 모두 안정적으로 출력됩니다.
- **스타일러스 4종(`AP500U`/`AP501U`/`AP600U`/`AP602U`) & 주사율 '최적화' 모드 개선:**
  - **`AP501U` 버튼 인식 보완** (삼성노트·스타노트 버튼 라우팅 개선, `BTP-131` 호환 유지).
  - **`AP600U` 에어 리모컨 중복 수정:** `두 번 두드리기(327)`를 재생/정지(`SLOT_MAIN`)로, `위/아래 밀기(334/335)`를 이전/다음으로 명확히 분리.
  - **주사율 '최적화' 모드 펜 간헐 끊김 해결:** 펜 호버·필기 활성 중 `120Hz` 고정 락(`min=120/max=120`)을 걸어 VRR 하강 순간의 끊김을 차단.
  - **`AP602U` 테일 길게 누르기 `지우개 홀드` 선택 추가** (기본값은 `에어 리모컨 전환` 유지) 및 **에어 리모컨 기본값 OFF**(`Settings.Global` 이관으로 삼성 기본 `ON` 오염 차단).
- **잠금화면 프리징·발열 예방 (`FolioCover`) & 버전별 1회성 ART 최적화:**
  - 북커버 홀 센서 400ms 디바운스·연타 차단 가드 추가로 잠금화면 비정상 기상/프리징·발열 위험을 예방했습니다.
  - 새 릴리스 업그레이드 후 첫 정상 부팅에서 **딱 1회**만 OTA 미커밋 고아 `.staged` ART 캐시(`170~346 MB`)를 자동 정리하고, 패치/바인드마운트된 핵심 5종(`설정`·`LenovoPenKB`·`블루투스`·`홈`·`SDHMS`)을 **`speed-profile` 네이티브 AOT**로 즉시 컴파일합니다.
  - 불필요한 레거시 스크립트/RC 데드파일 정리 및 10분 자동 실사용 + 10분 딥슬립(양 기기 `0 mAh`, 크래시/ANR/툼스톤 0건) 검증 완료.

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- **듀얼 오디오 노이즈(치지직) 완전 해결:** QTI AIDL 오디오 HAL(`libaudiohal@aidl.so`) SW A2DP 부분 쓰기 보정 및 QTI BT AIDL 세션 정합성 패치로 듀얼 오디오 동시 재생 시 발생하던 지지직 노이즈·무음을 해결했습니다.

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **듀얼 오디오 QTI 오프로드/AIDL 세션 정합화:** `TB520FU` 전용 `btaudio_offload_if.so` 및 `libbluetooth_audio_session_aidl_qti.so` 바인드 마운트 패치로 듀얼 오디오 노이즈·무음을 완전 해결했습니다 (`/odm`·`/vendor`·`vendor_boot`·`dtbo` 무변조 유지).

</details>

<details>
<summary><strong>Release v1.6 (2026-12-21 · Prep Tool v1.3.3)</strong> — 스타일러스 4종·에어 리모컨 완성 · 요가패드 펜 부착 대기 광탈 해결 · 로컬 OTA 안정화/온라인 확인 · Y704 NTFS SD & GPU 최적화</summary>

#### 양 기기 공통
- **레노버 스타일러스 4종(`AP500U`/`AP501U`/`AP600U`/`AP602U`) 통합 지원 & 에어 리모컨:**
  - `AP602U` 실물 튜닝(연속 필기 연필 진동, 스퀴즈 1회 에어 커맨드·호버 펜 전환·홀드 지우개, 테일 1회 삼성노트·2회 실행취소·길게누름 에어 리모컨 토글) 및 `AP500U`/`AP501U`/`AP600U` 버튼·제스처 통합 지원.
  - **One UI 통합 에어 리모컨:** 미디어 재생/다음곡/이전곡, 카메라 촬영/줌, PPT·갤러리·이북 슬라이드 넘기기, 유튜브 쇼츠·릴스·틱톡 스와이프 지원(길게 누름 = 이전).
  - **주요 필기 앱 버튼 완벽 호환:** 삼성노트(갤럭시 스토어 최신판) 홀드-투-지우개·호버 펜 전환, 스타노트·플렉슬 펜 전환 및 가상 지우개 동시 지원.
- **로컬 OTA 안정화 & 온라인 최신 버전 확인 (`v1.6`부터 버튼 1회 확인 지원):**
  - Virtual A/B 병합 안정화(`4초대` 단일 머지 완료), `[설정 → 소프트웨어 업데이트]`에 **'최신 버전 확인'** 버튼 추가(GitHub `ota.json` 연동 → 최신 내역 및 Google Drive 바로가기).
  - **Delta OTA 이중 안전 가드:** 기반 버전 불일치 및 비활성 슬롯(`vbmeta`/`vendor_boot`) 오염 감지 시 Delta OTA를 사전 차단하고 `OneUI Prep Tool` 1회 풀 EDL(`NO-WIPE`) 복원 안내.
- **시스템 안정성·UI·편의성 대폭 개선:**
  - **첫 부팅 직후 자동회전 센서 멈춤 자동 복구** · **돋보기 딥슬립 중 충전기 분리 크래시(패스트부트 재부팅) 해결** · **부팅 `SvcAgent` 크래시 제거**.
  - **홈/독바·Good Lock Home Up 85% 및 3버튼 고정 태스크바 하단 잘림 해결**, One UI 9 순정 카메라 아이콘 자동 반영, 기기 전체 초기화(공장초기화) 안정화.
  - **Win11 휴대폰과 연결 개별 앱 가로모드 지원** · **Wi-Fi 태블릿 비GMS 앱 위치 폴백** · **Dolby Atmos 설정 초기화 오류 교정**.

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- **외장 microSD 카드 NTFS 네이티브 지원** (삼성 내 파일·시스템 레벨 바로 인식).
- **GPU DVFS 성능 최적화 (`1100/900/607 MHz` `IPerf2`)**, 게임 모드 해상도 스케일 보호, 전원 버튼·게임 패널 복귀(`PanelReturn`) 및 LegionSpace `'메모'` 표시 수정.
- **수동 BLE 펜 스캔·페어링 UI** 및 삼성 순정 **에어 커맨드** 활성화.

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **[치명적 수정] 펜 부착 시 대기 배터리 광탈(Doze 영구 차단) 원천 해결:** 펜 역방향 무선충전(`wls_tx`)이 본체 무선충전으로 오인되어 Doze가 막히던 문제를 수정해 펜을 붙인 상태에서도 정상 Doze 및 10분 딥슬립 `0 mAh` 달성.
- **양 슬롯 `vbmeta` 자동 동기화 가드** 내장(PRC/ROW/순정/KSU 통합 Delta OTA 안정성 강화), Qi 자석 부착 BLE 자동 페어링 보강, 중복 펜 입력 설정 정리.

#### PC 도구 (`OneUI_Prep_Tool v1.3.3`) & 참고
- **`TB520FU` 1클릭 `fastboot oem clearindex` 초고속 롤백 0 초기화** (잠금 상태 `8ms` 완료, 기존 EDL+TWRP 폴백 유지).
- **루팅 기기 `Shell` 루트 권한 미승인 정밀 감지·권장 알림** (공식/스푸핑 매니저 구분, 미루팅 오탐 0).
- **C-to-C USB 3.0+ 케이블 USB 2.0 오탐 수정** (유선 실측 벤치마크 우선 적용으로 불필요한 Wi-Fi 우회 방지).
- **구버전·비활성 슬롯 오염 감지 및 1회 풀 EDL(`NO-WIPE`) 복원 안내** · 보안/EDL/복원 P0·P1 전면 보강.
- Play Integrity 우회는 루팅 후 [주딱 가이드 글](https://gall.dcinside.com/mgallery/board/view/?id=andtabcus&no=26488) 참고.

</details>

<details>
<summary><strong>Release v1.5 (2026-12-16 · Prep Tool v1.3.1)</strong> — OTA 무한부팅 해결 · 북커버 순정 일원화 · 고정모드 앱별 주사율 · 홈/독바 확대 · 요가패드 롤백 0 초기화</summary>

#### 양 기기 공통
- **로컬 OTA 무한 재부팅·비행기모드 먹통 3단계 근본 해결:** Pre-reboot Dexopt + 안전 체크포인트 + 삼성 복구모드 오작동 차단 → '지금 다시 시작' 1회로 약 20초 만에 데이터·앱 그대로 정상 부팅.
- **북커버(폴리오 커버) 삼성 순정 메뉴 일원화:** 펜 설정 중복 제거 → `[설정 → 유용한 기능 → 액세서리]`('화면을 자동으로 켜고 끄기'·'자동 잠금해제') 직접 연동, OFF 시 센서 즉시 해제.
- **주사율 고정모드 앱별 설정 지원 & 최적화모드 전환 개선:** 고정모드에서도 앱별 주사율 적용·복귀, 최적화모드 홈↔앱 전환 부드러움 개선(절전 즉시 하강 유지), 유휴 폴링 제거로 10분+ 딥슬립 `0 mAh` 확인.
- **기본 홈·하단 독바 아이콘 확대(+14~15%) & 가로모드/Home Up 1:1 동기화.**
- **블루투스 오디오 호환성 영구 유지** (AAC/LDAC/게임 무음 방지 패치 향후 자동 유지).

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **`OneUI_Prep_Tool v1.3.1` — 고보안패치(픽셀OS 11월 등) 롤백 인덱스 0 자동 초기화:** `lapiSwitch`(GPLv3) 이식, 원클릭 롤백 0 초기화 → 순정 리커버리 원복 → One UI 9(8월) 연속 설치.
- **비공식 펜 `AP602U`(Tab Pen Pro 2) 진동 & 엄지 더블클릭 1차 개선.**

</details>

<details>
<summary><strong>Release v1.4 (2026-12-15)</strong> — BT 게임 오디오·AAC/LDAC · Dolby Atmos · 외장 모니터/DeX 터치패드 · 게임 부스터 FPS · 요가패드 통합 OTA</summary>

#### 양 기기 공통
- **블루투스 게임 오디오 먹통·지지직·무음 전면 해결 & AAC/LDAC 복구** (에어팟·버즈2/3/4 프로·샥즈 정상 출력 / 충돌 원인 SSC·UHQ 비활성화).
- **Dolby Atmos (돌비 애트모스) 정상 복구.**
- **외장 모니터(USB-C DP) 정상화 & DeX 터치패드 커서 완전 복구:** 4K 60Hz / QHD·FHD 120Hz 실제 출력, 1/4 잘림 해결, `[외부 디스플레이]` 메뉴 이동.
- **선명한 화면 고급 설정 색상 튐 해결** · **삼성 게임 부스터 실시간 FPS 복구** · **레노버 게임 보기 여백 순수 검정색** · **Play 스토어 디바이스 케어 숨김** · **화면 자동 꺼짐 30분/사용 안 함 추가.**

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **PRC/ROW 단일 통합 Delta OTA 도입** (v1.2→v1.3 설치 루프 해결).
- **펜 충전 팝업 1초 무한 깜빡임 수정** 및 `AP602U` 모델명·1차 진동 보강.

</details>

<details>
<summary><strong>Release v1.3 (2026-12-14 · Prep Tool v1.2.7)</strong> — Zero-LSPosed 내장 · 갤러리 AI · 대기 배터리 최적화 · 펜/S펜/모니터 통합 · 세컨드 스크린</summary>

#### 양 기기 공통
- **Zero-LSPosed 전 기능 네이티브 내장** (비루팅 순정 100% 동일 동작).
- **클린 설치 후 USB MTP·디버깅 오류 수정** · **BT 음향/LDAC/멀티포인트 개선** · **갤러리 AI 4모드 정상화.**
- **대기 배터리(Deep Doze)·발열 대폭 최적화** · **펜/키보드/S펜/외부 모니터 통합 설정** · **PC 세컨드 스크린 직접 연결 복구** · **홈/독바 연동 1차** · **게임 부스터 CPU/GPU/RAM 갱신 & PDI 크래시 제거.**
- **`OneUI_Prep_Tool v1.2.7`:** 풀롬 기본값 `WIPE · 순정` 변경 (기존 One UI 9 기기는 자동 `NO-WIPE`).

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- **유튜브 등 영상 일시정지 후 화면 멈춤 해결** · **삼성 '내 파일' microSD 표시 복구** · **레노버 게임 패널 바깥 터치 닫기.**

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **Tab Pen Pro 필기 진동·소리·제스처 & 전용 키보드 매핑 내장** · **대기 누수 백그라운드 추가 정리** · **2026-08 보안패치 유지 및 9월+ 사전 경고.**

</details>

<details>
<summary><strong>Release v1.2 (2026-12-10)</strong> — PIN 영구 잠금 해결 · 게임 부스터/성능모드 · 듀얼 앱 전체 해제 · 펜 120Hz · Wi-Fi 6E</summary>

#### 양 기기 공통
- **PIN/비밀번호 변경 시 영구 잠금 해결** · **삼성 게임 부스터 정상화** · **듀얼 메신저 모든 앱·게임 복제 해제.**
- **펜 사용 시 120Hz 자동 최적화** · **선명한 화면 RGB 화이트밸런스 수정** · **게임 소리 찢어짐 / `scrcpy` 끊김 / 한국 Wi-Fi 6E 개선.**

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- **레노버 성능 모드(4.32GHz 등) 정상화** · **레노버 성능 모니터 강제 종료 수정** · **21:9 울트라 와이드 화면 깨짐 해결.**

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **어두운 곳 오동작 방지 팝업 해결** · **퀵쉐어 실패 해결** · **빅스비 먹통 수정** · **전용 키보드 오른쪽 Alt 한/영 전환** · **충전 바이패스 실기 검증 완료.**

</details>

<details>
<summary><strong>Release v1.1 (2026-12-09 · Prep Tool v1.2.6)</strong> — USB 디버깅 OFF MTP 해결 · 충전 바이패스 개선 · 60% 충전 제한 해제</summary>

#### 양 기기 공통
- **USB 디버깅 OFF 상태 PC 파일 전송(MTP) 잠김·끊김 해결** · **충전 바이패스 전면 개선** · **기존 ZUI 60% 충전 제한 자동 해제.**
- **`OneUI_Prep_Tool v1.2.6`:** 느린 USB 2.0 백업 차단(USB 3.0 / LAN 전용), 통신 안정화 및 불필요 경고 숨김.

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- **레노버 게임 도우미 UI 쏠림·겹침 수정.**

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **전용 펜(`AP600U`) 및 키보드 한/영 키 초기 지원 추가** *(v1.2~v1.3에서 완성)*.

</details>

<details>
<summary><strong>Release v1.0 (2026-12-08 · 첫 정식 배포 · Prep Tool v1.2.5)</strong> — Verified Boot Green · Widevine L1 · 통합 로컬 OTA · 고속 부팅</summary>

#### 양 기기 공통
- **부트로더 잠금(`Verified Boot Green`) · Widevine L1 · SELinux Enforcing 정식 달성** (Knox 관련 서비스·퍼스널 데이터 인텔리전스·오프라인 AI 제외 대부분의 One UI 핵심 기능 작동).
- **순정/KernelSU 통합 단일 로컬 OTA** & **`OneUI_Prep_Tool v1.2.5`**(9008 드라이버 + 내장 6-LUN EDL 플래셔).
- 첫 부팅 46초 지연 해결(20초대 부팅) · 안면 인식 · 순정 ZuiCamera · RAM Plus 진성 ON/OFF · 30Hz 유휴 드롭 & 앱별 주사율 · 제스처 · SD/OTG · SMB3.

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- `SM-X840` 모델 정합 · 순정 750니트 밝기/자동밝기 곡선 · 전용 독바 RRO · 홀센서 북커버.

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- `SM-X940` 모델 정합 · **상단 전원버튼 Goodix 측면 지문인식 완전 활성화** · 순정 650니트 144Hz 밝기 곡선 · PRC/ROW 듀얼 리전 지원.

</details>

---

## English Changelog (Click to Expand)

<details>
<summary><strong>🌐 View Full English Changelog (v1.0 ~ v1.20)</strong></summary>

<details open>
<summary><strong>Release v1.20 (2027-01-02 · Latest)</strong> — FlipFont Enforcing Fix · Gallery T-Button Crash Fix · 4-Tier Refresh Rate UI (Max/Adaptive 120Hz/Standard/Fixed) · Blur Stutter &amp; BoostFramework · Vivid/3000ms Auto-Brightness · 144/165Hz Stylus Cap · Dolby Speaker Bass · TB520FU ZuiCamera GalleryBridge</summary>

#### Common (Both Devices)
- **Fixed Galaxy FlipFont (Built-in, Galaxy Store &amp; Custom) under 0-Permissive Enforcing (`system_ext_sepolicy.cil`, `system_ext_file_contexts`):**
  - Added 14 stock `SM-X840` `app_fonts_data_file` (`/data/app_fonts`) SELinux rules and `file_contexts` parity (`0` permissive domains, `+0` strict neverallows, `0 AVC`).
- **Fixed Samsung Gallery T-Button Text Extraction `SIGABRT` Crash (`libSmartScan.camera.samsung.so`):**
  - Root-caused the crash when tapping the `T` button on camera photos (JPEG): `DocumentScanner.findDocument` → `/system/lib64/libSmartScan.camera.samsung.so` (`NNet::init_net_options`) called `std::string::substr(npos)` on an empty model path when Samsung-only `/vendor` SNAP models were absent, throwing uncaught `std::out_of_range`.
  - Applied a surgical 1-bit ARM64 patch (`0x4bce8: csinv → csel`, normal paths 100% unchanged) in shared `/system/lib64`, surviving all Galaxy Store Gallery updates (`15.9.02.2+`). Live-verified on real JPEG photos on both tablets (`0` crashes, extracted text + translate/copy/share capsules visually confirmed).
- **4-Tier Refresh Rate UI &amp; Adaptive Per-App Peak Lift (`SecSettings.apk`, `oneui-sehbt.jar`):**
  - Expanded **Settings → Display → Motion smoothness** to **Maximum (default, 165/144Hz adaptive) · Adaptive (120Hz) · Standard (60Hz) · Fixed (30–165/144Hz)** + **Refresh rate by app**.
  - Updated `AppRefreshBridge` so per-app `144/165Hz` rules temporarily lift `peak_refresh_rate` while using Adaptive `120Hz` and safely restore `120.0Hz` on exit.
- **Reduced Recents / App-Switch Blur Stutter (`surfaceflinger`, `services.jar`):**
  - Increased `SkiaRenderEngine` GPU cache multiplier (`3.5× → 6.0×`, `132.48 MiB`) and wired Qualcomm `BoostFramework.perfHint` (`0x1083`/`0x1081`) in `services.jar`.
- **Restored Vivid White Balance &amp; 3000ms Auto-Brightness Darkening Debounce (`services.jar`):**
  - Restored Vivid default white balance (`0, 9, 257`, keeping `ColorMode=9` and Natural untouched) and `3000ms` auto-brightness darkening debounce.
- **Improved 144/165Hz Stylus Compatibility &amp; `LenovoPenKB v1.0-r32` (`services.jar`, `oneui-sehbt.jar`, `LenovoPenKB.apk`):**
  - Added proactive ceiling-only `120Hz` stylus cap and `LenovoPenKB` `120Hz` toggle while preserving `144/165Hz` during normal use.
- **Restored Per-Model Dolby Atmos Speaker Bass Tuning (`oneui_dax-default.xml`):**
  - Restored per-board speaker bass curves in Samsung `3.10.2` DAX schema.

#### Device-Specific
- **`TB322FC` (Y700 4Gen):** Added one-shot `repair_zui_game_v120()` hook in `oneui_app_pins.sh` for `v1.17`/`v1.18` clean-WIPE installs (preserves default `peak_refresh_rate=165.0` and explicit user denials).
- **`TB520FU` (YogaPad Pro 12.7):** Added `GalleryBridge` parity to `ZuiCamera.apk` so tapping the thumbnail preview opens Samsung Gallery seamlessly (`TB322FC` already at parity).

> **v1.19 → v1.20 · One-Click Unified Stock/KSU Delta OTAs ×2 &amp; Prep Tool v1.4.0 (GitHub Release v1.20)**  
> **TB322FC (Y700 4Gen):** [v1.19→v1.20 (53.73 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.20/TB322FC_OneUI9_v1.19_to_v1.20_Delta_OTA.zip)<br>
> **TB520FU (YogaPad Pro 12.7):** [v1.19→v1.20 (188.48 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.20/TB520FU_OneUI9_v1.19_to_v1.20_Unified_Delta_OTA.zip)<br>
> **PC Tool:** [OneUI_Prep_Tool_1.4.0.exe (52.34 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.20/OneUI_Prep_Tool_1.4.0.exe)<br>
> `/vendor` · `/odm` · `vendor_boot` · `dtbo` · `vbmeta.img` · `persist` · `/product` 100% untouched; `TB520FU` preserves Aug 2026 rollback track (`1785888000`); live-verified 0-Permissive Enforcing, `+0` strict neverallows, 10-min deep sleep &amp; active soak, `Play Integrity 3/3 STRONG` &amp; `Widevine L1`.

</details>

<details>
<summary><strong>Release v1.19 (2027-01-02 · Prep Tool v1.4.0)</strong> — Smart View / Wireless DeX / Second Screen Enforcing Fix · DeX Extended Mode Black Wallpaper Fix · Game Booster Battery Saver Fix · TB520FU Clean-WIPE ZuiCamera Auto-Repair · One-Click Online OTA · Dual-Slot KSU v3.5.0 Sync · Prep Tool v1.4.0</summary>

#### Common (Both Devices)
- **Fixed Smart View, Miracast, Wireless DeX (incl. UIBC `/dev/uhid`), Second Screen &amp; Samsung Flow Mirroring under 0-Permissive Enforcing (`system_ext_sepolicy.cil`):**
  - Root-caused the `WFDNetworkSession socket failed (Permission denied)` 30s timeout and `6.1s` `secmm.wfd.engine` startup stall introduced after `v1.14` 0-Permissive Enforcing (stock Samsung `remotedisplay` vendor rules were missing on untouched Lenovo `/vendor`).
  - Added the exact 47 stock `SM-X840` `remotedisplay` parity rules (`netdomain`, `hal_codec2/omx/allocator/graphics_allocator_client`, `uhid_device`, `audio_prop`/`wifi_prop`, `mediaserver`/`surfaceflinger`/`audioserver`/`mediaswcodec`/`mediametrics`/`hal_graphics_composer` IPC) while maintaining **`0` permissive domains &amp; `+0` strict neverallows** (`TB322FC 36==36`, `TB520FU 109==109`).
  - Live-verified `secmm.wfd.engine=1` startup in **`138–276 ms`** (down from `6,088 ms`), with Smart View, Wireless DeX, Wired USB-C DeX, and Second Screen (`c2.qti.avc.decoder` HW decode `8.26 ms` / 0 drops) all working with **0 functional AVCs**.
- **Fixed DeX Extended Mode Wallpaper Turning Solid Black (`system_ext_file_contexts`, `system_ext_sepolicy.cil`, `zz_oneui_app_pins.rc`):**
  - Root-caused black DeX wallpaper changes: `WallpaperManagerService` creates `/data/system/users/0/wallpaper_desktop*` and `wallpaper_lock_images/`, which fell back to `system_data_file:s0` because stock Samsung `vendor_file_contexts` labels were absent on untouched Lenovo `/vendor`, causing SELinux Enforcing to block Binder FD handoff to `SystemUI` `ImageWallpaper`.
  - Added the 10 stock `SM-X840` `wallpaper_file` path patterns to `system_ext_file_contexts`, 5 stock `wallpaper_file` SELinux rules (`0` permissive, `+0` strict neverallows), and `post-fs-data` `restorecon` so existing files self-heal on boot.
- **Fixed Samsung Game Booster Battery Saver False Rollback &amp; Permanent Lockout (`oneui-sehbt.jar`):**
  - Eliminated false `FAILED_WRITE_ROLLED_BACK` triggers caused by volatile cpufreq min/max fluctuations (`Arrays.equals(before.limits, after.limits)`) during repeated Performance / Balanced / Battery Saver toggling, and fixed `failureEpoch` staying stuck (`FAILED_REQUEST_WAITING_FOR_CHANGE`) across mode changes.
  - Replaced with governor + HAL reported-mode verification + bounded `readAfterWrite` settle retry (up to `3×25 ms`, invalidating 15s cache) and immediate `failureEpoch` reset whenever the requested mode changes (`20,082` JVM assertions + 13/13 consecutive rapid 3-mode live HAL switches verified on both boards).
- **Fixed Clean-WIPE `ZuiCamera` "Missing Permissions" Error &amp; Added Automatic Boot Repair (`oneui_app_pins.sh`, especially `TB520FU`):**
  - Root-caused why clean-WIPE `v1.17`/`v1.18` `TB520FU` installs showed *"missing required permissions"* in stock `ZuiCamera` (`targetSdk=36`) even after granting every visible permission in Settings: `seed_camera()` checked `NF==2`, which never matched Android 17 `dumpsys package` lines ending in `, flags=[ ... ]`, leaving hidden legacy `READ/WRITE_EXTERNAL_STORAGE` ungranted, while `seed_appop()` skipped `default; rejectTime=...`.
  - Fixed `seed_camera()` and `seed_appop()` for Android 17 formats and added a one-shot `oneui_zui_camera_seed_v119` boot hook so **already-wiped `v1.17`/`v1.18` tablets recover automatically on first boot after `v1.19` OTA without needing ADB**.
- **One-Click Online Delta OTA Resumed (`v1.18 → v1.19`):**
  - Devices on `v1.18` can now update with one click in **Settings → Software update** (automatic download, SHA-256 check, and install; `v1.16`/`v1.17` users should apply `v1.18` once via Local OTA first).
- **⚠️ [Important for Root Users] One-Time `KernelSU-Next v3.5.0` Dual-Slot Alignment:**
  - Root users who upgraded `v3.4.2 → v3.5.0` via the single-slot `v1.18 KSU v3.5.0 Upgrade OTA` may land on the opposite slot (still holding old `UAPI 5` `init_boot`) after installing `v1.19`, causing KSU Manager to warn *"kernel version (5) too low"* and pause modules.
  - **Permanent One-Time Fix:** After updating to `v1.19`, flash your device's **`v1.19_KSU_v3.5.0_Upgrade_OTA.zip` (~2.3 MiB)** once via Local OTA (direct GitHub links below). Both slots will then hold `KSU v3.5.0 (UAPI 7)`, permanently preventing this issue on all future OTAs (`v1.20+`). *(NEVER use in-app `Direct Install` — it breaks `Verified Boot Green`!)*

#### PC Tool (`OneUI_Prep_Tool v1.4.0`)
- **Faster Locked Pre-Flash SHA-256 (80 files / `16.19 GiB`) + Real-Time Progress &amp; Slow-I/O Warning:**
  - Replaced silent double-open locking with single-open `FILE_FLAG_SEQUENTIAL_SCAN` hashing, live `0–100%` progress bar + `GiB (%, MB/s)` telemetry, and `<15 MB/s` slow-I/O guidance (antivirus/OneDrive real-time scan).
- **Full `0–100%` Determinate Progress Bars Across Backup &amp; Restore (`575` automated tests):**
  - Added continuous determinate progress bars with numeric `%` readouts across Full Backup (`7z t -bsp1`, `.7z` SHA-256), Full Restore (preflight SHA-256/TAR scan, 7-Zip extract, transfer), and Basic Backup/Restore.

> **v1.18 → v1.19 · One-Click Unified Stock/KSU Delta OTAs ×2 &amp; Dual-Slot KSU v3.5.0 Sync OTAs ×2 &amp; Prep Tool v1.4.0 (GitHub Release v1.19)**  
> **TB322FC (Y700 4Gen):** [v1.18→v1.19 (0.17 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.19/TB322FC_OneUI9_v1.18_to_v1.19_Delta_OTA.zip) · [v1.19 KSU v3.5.0 Dual-Slot Sync (2.29 MiB · Root Only)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.19/TB322FC_OneUI9_v1.19_KSU_v3.5.0_Upgrade_OTA.zip)<br>
> **TB520FU (YogaPad Pro 12.7):** [v1.18→v1.19 (0.23 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.19/TB520FU_OneUI9_v1.18_to_v1.19_Unified_Delta_OTA.zip) · [v1.19 KSU v3.5.0 Dual-Slot Sync (2.30 MiB · Root Only)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.19/TB520FU_OneUI9_v1.19_KSU_v3.5.0_Upgrade_OTA.zip)<br>
> **PC Tool:** [OneUI_Prep_Tool_1.4.0.exe (52.34 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.19/OneUI_Prep_Tool_1.4.0.exe)<br>
> `/vendor` · `/odm` · `vendor_boot` · `dtbo` · `vbmeta.img` · `persist` (and `TB322FC` `/product`) 100% untouched; `TB520FU` preserves Aug 2026 rollback track (`1785888000`); live-verified `ota_downloads/` Enforcing OTA E2E (0 AVC), 0-Permissive Enforcing, `Play Integrity 3/3 STRONG` &amp; `Widevine L1`.

</details>

<br>

<details>
<summary><strong>Release v1.18 (2027-01-01 · Critical Hotfix)</strong> — Permanent Online OTA Error Code 9 (FUSE-BPF SELinux) Fix · Unified v1.16/v1.17→v1.18 Local Delta OTAs · KernelSU-Next v3.5.0 (33808) Full Firmware &amp; Optional Root Upgrade OTA</summary>

#### Both devices
- **Permanent Fix for Online OTA 'Payload Read/Transfer Error (Code 9)' (`system_ext_sepolicy.cil`):**
  - Root-caused the `v1.16`/`v1.17` Online OTA `ErrorCode::kDownloadTransferError (9)` failure on live hardware: under Android 17 FUSE-BPF passthrough, `update_engine` was denied backing-file reads on `Android/data/com.android.settings/cache/ota_downloads` (`dm-71`, `media_rw_data_file`).
  - Added minimal `(allow update_engine media_rw_data_file (file (read getattr)))` (`0` permissive domains, `+0` strict neverallows: `TB322FC 36==36` / `TB520FU 109==109`) and live E2E-verified real `ota_downloads/` payload handoff on both tablets (`0% → 100% ErrorCode::kSuccess`, `0` `media_rw_data_file` AVCs).
- **[Required Once for v1.16 / v1.17] Apply `v1.18` Once via Local OTA:**
  - Because older `v1.16`/`v1.17` policies reject the online cache path with Code 9, install `v1.18` once via **Local OTA (Settings → Software update → Choose local update file)**. Starting from `v1.19+`, one-click Online OTA will work normally.
  - The `v1.16 → v1.18` unified Delta includes all `v1.17` improvements (BT SW SSC/Offload/Dual Audio, Samsung Game Booster↔Lenovo HAL, Galaxy Avatar Camera, Selfie PIP, and 100+ audit fixes).
- **KernelSU-Next `v3.5.0 (33808)` Support (Bundled in Full Firmware · Optional Upgrade OTA for Existing Root Users):**
  - Fresh EDL `v1.18` full firmware bundles Method A AVB-signed `KernelSU-Next v3.5.0` (no changes required in `OneUI_Prep_Tool v1.3.9`).
  - Existing root users can either **stay on `v3.4.2`** or flash the optional **~2.3 MiB `v1.18 KSU v3.5.0 Upgrade OTA`** (direct GitHub Release v1.18 links below) once after updating to `v1.18`.
  - **⚠️ Required Step After Upgrading to `v3.5.0` (`UAPI 5 → 7`):** Right after rebooting into `v3.5.0`, modules pause safely due to the KernelSU UAPI bump (`5→7`). **Uninstall the old spoofed v3.4.2 Manager → install &amp; open the official `KernelSU Next v3.5.0` Manager APK once (auto-updates `/data/adb/ksud`) → reboot once more** to reactivate all modules and `Play Integrity 3/3 STRONG`. *(NEVER use in-app `Direct Install` — it breaks `Verified Boot Green`!)*

> **v1.18 · Unified Stock/KSU Local Delta OTAs ×4 &amp; Optional Root-Only KSU v3.5.0 Upgrade OTAs ×2 (Direct GitHub Release v1.18 Links)**  
> **TB322FC (Y700 4Gen):** [v1.16→v1.18 (167.19 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB322FC_OneUI9_v1.16_to_v1.18_Delta_OTA.zip) · [v1.17→v1.18 (0.24 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB322FC_OneUI9_v1.17_to_v1.18_Delta_OTA.zip) · [KSU v3.5.0 Upgrade (2.29 MiB · Root Only)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB322FC_OneUI9_v1.18_KSU_v3.5.0_Upgrade_OTA.zip)<br>
> **TB520FU (YogaPad Pro 12.7):** [v1.16→v1.18 (164.21 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB520FU_OneUI9_v1.16_to_v1.18_Unified_Delta_OTA.zip) · [v1.17→v1.18 (0.16 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB520FU_OneUI9_v1.17_to_v1.18_Unified_Delta_OTA.zip) · [KSU v3.5.0 Upgrade (2.30 MiB · Root Only)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.18/TB520FU_OneUI9_v1.18_KSU_v3.5.0_Upgrade_OTA.zip)<br>
> `/vendor` · `/odm` · `vendor_boot` · `dtbo` · `vbmeta.img` · `persist` (and `TB322FC` `/product`) remain 100% untouched. `TB520FU` preserves the `2026-08` rollback track (`1785888000`); both devices are live-verified on `0-Permissive Enforcing`, `Play Integrity 3/3 STRONG`, and `Widevine L1`.

</details>

<details>
<summary><strong>Release v1.17 (2027-01-01 · Prep Tool v1.3.9)</strong> — Bluetooth SW SSC 48kHz/24-bit &amp; Enforcing Offload/Dual Audio Fix · Samsung Game Booster Perf/Balanced/Battery Saver ↔ Lenovo HAL (Both Boards) · Galaxy Avatar Camera &amp; Screen Recorder Selfie PIP · 100+ Full-Audit Fixes · Prep Tool v1.3.9</summary>

#### Both devices
- **Bluetooth Audio R4 Overhaul (`oneui_Bluetooth_v13.apk` · `oneui_libbluetooth_jni_v14.so`):**
  - Fixed a hidden `v1.14+` Enforcing SELinux regression where `vendor_default_prop` denials silently disabled AAC/LDAC HW offload (switched to `bluetooth_prop`: `persist.bluetooth.samsung.a2dp_offload.cap`).
  - Unlocked **Software SSC (`48kHz/24-bit`)** for single-peer Samsung Galaxy Buds and removed the 1-second restart lockout (`0x68cbb8`) that triggered QTI AIDL `-38` fast-forward on Dual Audio/peer transitions (live-verified: Buds4 Pro SW SSC, Shokz AAC HW offload, LDAC 96kHz/32-bit/990kbps HW offload, Dual Audio SW SBC + automatic SSC recovery on pause).
- **Samsung Game Booster Performance / Balanced / Battery Saver ↔ Lenovo Performance HAL Integration (`oneui-sehbt.jar` + SELinux):**
  - Fixed Samsung Game Booster performance presets having zero hardware effect while FPS/Resolution worked. Reads official Samsung `gamemanager` Binder (`TX #1`/`#16`) + `GOS IPM` `Settings.Secure.allow_more_heat_value` at 750 ms cadence to drive Lenovo `IPerformance/default` CPU governors and `QTI Perf2` GPU max-frequency caps live across both global and per-game custom overrides, automatically rolling back to `walt` + uncapped GPU on game exit/Home/screen-off while preserving Lenovo Legion mode (`provider=1`) 100%.
  - **`TB322FC` (`policy 0/6`):** Performance (`performance` / `1100 MHz`) · Balanced (`walt` / `900 MHz`) · Battery Saver (`conservative` / `607 MHz`).
  - **`TB520FU` (`policy 0/2/5/7`):** Performance (`performance` / `903 MHz`) · Balanced (`walt` / `720 MHz`) · Battery Saver (`conservative` / `500 MHz`).
- **Galaxy Avatar Camera (`AREmoji`) &amp; Screen Recorder Selfie PIP:**
  - Added standard Camera2 fallback &amp; null guards to `AREmoji.apk` (with stale OAT removed) restoring crash-free live preview and mask capture on both boards.
  - Removed `-pip` from `floating_feature.xml` so Selfie Video PIP works natively even on Galaxy Store-updated Samsung Capture with zero APK patching.
- **Comprehensive Full-Audit Hardening, Debloat &amp; Deep-Sleep Optimization:**
  - **OTA &amp; Settings (`SecSettings` 21 fixes · `oneui_app_pins.sh`):** Online/local OTA polish, atomic KSU OTA guard automatic double-reboot recovery (live-verified on both tablets), verified BT APEX mount rollback, boot-published `ro.oneui.hw_region`.
  - **Core JARs ×8 (35 fixes), System APKs ×4 (16 fixes) &amp; `oneui-sehbt` (19 fixes):** Stability/deep-sleep/race fixes across `framework`, `services`, `semwifi-service`, `FabricCryptoLib`, `QPerformance`, `UxPerformance`, `SystemUI` (including DeX reconnect unique-ID fix), `TouchWizHome_2017`, `SmartManager_v5`, `LenovoPenKB 1.0-r31`, and `--verify-bypass` hardware probe.
  - **SELinux &amp; Cleanup:** Pruned redundant grants (`-48`/`-54`), kept `strict neverallow +0` (`36==36` / `109==109`) &amp; `PERMISSIVE=0`, and safely removed 17 zero-consumer legacy/MTK files (`5.05 MiB`).

#### YogaPad Pro 12.7 only (`TB520FU`)
- **Removed raw `vbmeta` `dd` slot sync &amp; SELinux write grant:** Replaced with read-only `sys.oneui.slot_sync_status` reporting.
- **Configured Qualcomm `pineapple.api34` GPU driver (`/product/etc/build.prop`):** Set `ro.gfx.driver.1=com.qualcomm.qti.gpudrivers.pineapple.api34`.
- **Unlocked Native Lenovo Performance HAL:** Validated via AIDL V1 interface hash + 4-policy CPU topology (`policy 0/2/5/7`) with zero vendor-binary file reads (100% Treble 34.0 neverallow compliant).

#### PC Tool (`OneUI_Prep_Tool v1.3.9`)
- **`TB520FU` Hardware Region (`PRC`/`ROW`) Auto-Detection &amp; Safety Gate:** Cross-checks device-tree `region_country` across stock ZUI/ZUX and One UI 9 v1.17 (`ro.oneui.hw_region`), clearing stale selection and blocking flashing until explicit hardware-region confirmation on unknown/conflicting states.
- **Windows USB 3.0 Speed Detection &amp; Atomic Staged Backup/Restore:** Adds Windows hub/serial USB speed detection (`windows_usb.py`, zero root requests in Basic Mode), `/data/local/tmp` free-space (`1.2× + 2 GiB`) + remote SHA-256 staged storage restore verification, 7-Zip partial-archive test/hash atomic publication, FCM-only exclusion filtering, and failure-marker preservation.
- **Full-Audit EDL, Rollback, Diagnostics &amp; UI Hardening (`564` automated tests):** Blocks GPT/`userdata`/`vbmeta_system` overlapping writes, distinguishes measured vs SPL-estimated rollback verdicts (`SAFE`/`SPL ↑`/`HIGH`), hardens KSU download origins/redirects/signature pinning, redacts secrets in logs, guards window close &amp; prioritizes `Stop` during busy operations, and updates the user guide (`사용방법_필독.txt`).

> **v1.16 → v1.17 · Single unified Stock/KSU Delta OTA &amp; Prep Tool v1.3.9 (GitHub Releases One-Click Supported)**  
> [TB322FC 167.18 MiB](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.17/TB322FC_OneUI9_v1.16_to_v1.17_Delta_OTA.zip) · [TB520FU 164.16 MiB](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.17/TB520FU_OneUI9_v1.16_to_v1.17_Unified_Delta_OTA.zip) · [Prep Tool v1.3.9 (52.02 MiB)](https://github.com/xoey0814/OneUI9-Lenovo-Unofficial/releases/download/v1.17/OneUI_Prep_Tool_1.3.9.exe)<br>
> `/vendor` · `/odm` · `vendor_boot` · `dtbo` · `vbmeta.img` · `persist` (and `TB322FC` `/product`) remain 100% untouched. `TB520FU` preserves the `2026-08` rollback track (`1785888000`); both devices preserve `Play Integrity 3/3 STRONG`, Play Protect certification, and `Widevine L1`.

</details>

<details>
<summary><strong>Release v1.16 (2026-12-31)</strong> — One-Click Online Delta OTA &amp; Periodic Alerts · Fixed Local OTA DeadSystemException · Fixed Circle to Search Scroll &amp; Translate · Fixed Samsung Shared Calendar 1044 · Guarded Qualcomm QPerformance Launch Boost</summary>

#### Both devices
- **Fixed Local OTA `applyPayload` `DeadSystemException` (`SecSettings`):** Resolved Enforcing SELinux denials when selecting OTA ZIPs via Downloads, Recent, Samsung My Files, microSD, or USB OTG `content://` URIs (`MediaProvider` `media_rw_data_file` FD) using FUSE path remapping and safe staging with zero SELinux relaxation.
- **Added GitHub Releases One-Click Online Delta OTA, Periodic Alerts &amp; Redesigned One UI 9 UX (`SecSettings`):**
  - Check for updates, resume-download with SHA-256 verification, and install Delta OTAs directly inside Settings without leaving the tablet (100% manual local `.zip` OTA preserved).
  - **Periodic Background Alerts:** Daily / Every 3 days (default) / Weekly / Off with Wi-Fi-only toggle via Doze-friendly `JobScheduler` + `ETag (HTTP 304)` for zero idle drain.
  - **Rate-Limit Safety &amp; UX Redesign:** 60-second manual cooldown, `Retry-After` exponential backoff, conditional `OneUI Prep Tool` update banner, centered scrollable card dialog, and full-screen one-click update view cleanly verified on both 8.8" and 12.7" screens.
- **Fixed Samsung Calendar Shared Calendar Error (`1044 ERROR_NO_EXIST_THUMBNAIL_FOLDER`):** Auto-provisions `/data/sec` (`0711`) and dynamic-UID `/data/sec/sems` (`0700`) for `Samsung Experience Service` on boot under 0-Permissive Enforcing (`+0` strict neverallows).
- **Restored Guarded Qualcomm `QPerformance`/`UxPerformance` App Launch Boost:**
  - Restored the matching 10-file Lenovo Qualcomm performance bridge + `bootclasspath.pb` entries verified against Samsung Qualcomm One UI 9 stock ROMs (`SM-X710`, `SM-F976N`).
  - Surgically guarded the three unbounded `0 ms` / threshold-`800` methods in `ssrm.jar` (`setLauncherPromotion`, `triggerTopAppTaskBoost`, `triggerAnimationBoostQC`), cleanly activating Samsung `ActivityManagerPerformance`'s finite `2000 ms` `sched_per_task_boost` (`TB322FC` measured cold launch `-19.8%` median / `-28.9%` mean / Settings `-42.1%`, `0` leaked locks, `0` idle drain, `0` client QTI AVCs).
- **Fixed Circle to Search 'Scroll and Translate' (`framework.jar`):** Narrowed `OneUiSamsungIdentity` to `com.google.android.gms.unstable` only so GMS Heterodyne receives Samsung `SM-X840`/`SM-X940` feature flags (clearing the server-side `45716363=false` block and restoring live continuous scroll-translate) while preserving **Play Integrity `3/3 STRONG`** and **Play Protect `Device is certified`** (after an OTA upgrade, force-stop the Google app or reboot once if the button does not appear immediately).

> **v1.15 → v1.16 · Single unified Stock/KSU Delta OTA (GitHub Releases One-Click Supported)**  
> TB322FC `51.87 MiB` · TB520FU `52.45 MiB`  
> Preserved components include `/product` · `/vendor` · `/odm` · `services.jar` · `SystemUI` · `TouchWizHome_2017` · `SmartManager_v5` · `knoxsdk.jar` · `LenovoPenKB`. `TB520FU` stays on the `2026-08` rollback track.

</details>

<details>
<summary><strong>Release v1.15 (2026-12-31)</strong> — Fixed WIPE 64 GB Lock, Bluetooth, Game Booster 0% &amp; Enforcing NTFS · Smooth LCD Backlight Screen-Off Co-Dimming · Dolby DAP 2.4.0 DSP Unlock · BT Keyboard Right-Alt Han/Eng</summary>

#### Both devices
- **Fixed WIPE First-Boot 64 GB Storage Lock:** Resolved an Enforcing SELinux denial blocking `vold` from reading the `/system/bin/resize.f2fs` symlink (`vold → resize_exec lnk_file`), which caused clean WIPE installs on 256/512 GB tablets to stay capped at 64 GB.
- **Fixed Enforcing Bluetooth Crash &amp; Exhaustive Stock Samsung SELinux Hardening:** Fixed the `/data/log/bt` crash in `com.android.bluetooth` and cross-audited against stock Samsung `vendor_sepolicy.cil` to harden storage, SD/OTG, `/data/log`, audio/camera, and Android 17 `*_36` domains (`0` permissive domains, `+0` strict neverallows preserved).
- **Fixed Samsung Game Booster FPS, CPU, GPU &amp; RAM Stuck at `0`:** Under v1.14 Enforcing, `GameTools_Dream` (`platform_app`) was denied reads on GPU (`vendor_sysfs_kgsl`) and CPU (`/proc/stat`), producing an empty GPU list whose `NaN` mean threw before publishing all four metrics. Restored KGSL/CPU reads, `/sys/kernel/gpu` (`sysfs_gpu`), dedicated `perfmond`/`perfsdkserver` socket labels, and `GOS` sensor property access so live FPS, CPU, GPU, and RAM display normally.
- **Smoother Screen-Off LCD Backlight Co-Dimming (`services.jar` `DisplayPowerState$4`):** Eliminated the glowing black LCD backlight lingering at full brightness during Samsung's 320 ms `ColorFade` by co-dimming transient Display-0 backlight smoothly in sync with the fade (preserves `0/5` full panel power cycles on rapid wake cancellation; zero impact on knock-on or external DeX).
- **Unlocked Samsung Dolby Atmos DAP 2.4.0 &amp; Spatializer DSP (`libswdap_legacy.so` &amp; `libswspatializer_legacy.so`):** Fixed the device check mismatch that bypassed EQ/surround/dialogue processing on profile changes via a BTI-safe 8-byte ARM64 patch, restoring real Dolby 2.4.0 audio processing on both speakers and USB headsets.
- **Enabled Bluetooth Keyboard Right-Alt Han/Eng Switching (`ro.csc.country_code=KOREA`):** Aligned the CSC country code so Right-Alt toggles Korean/English natively with stock Samsung Keyboard.
- **Fixed External Storage NTFS Under Enforcing:** Corrected `/system/bin/fsck.ntfs` SELinux context to `fsck_exec` so NTFS external microSD cards mount cleanly under Enforcing on `TB322FC`.

#### YogaPad Pro 12.7 Only (`TB520FU`)
- **Added Official USB-C OTG NTFS Support:** Bundled Enforcing-compatible NTFS binaries and libraries (`vold`, `fsck.ntfs`, `mount.ntfs`, `mkfs.ntfs`, `libfuse-lite.so`, `libntfs-3g.so`) for USB-C OTG NTFS drives on `TB520FU`.
- **Fixed Media Codecs XML SELinux Label (`oneui_media_codecs_pineapple_vendor.xml`):** Corrected the bind-mount source file label from `system_file` to `vendor_configs_file` so hardware codec services read it cleanly under Enforcing.

> **v1.14 → v1.15 · Single unified Stock/KSU Delta OTA**  
> TB322FC `11.63 MiB` · TB520FU `12.23 MiB`  
> Preserved components include `/product` · `/vendor` · `/odm` · `framework.jar` · `SecSettings` · `SystemUI` · `TouchWizHome_2017` · `SmartManager_v5` · `knoxsdk.jar` · `LenovoPenKB`. `TB520FU` stays on the `2026-08` rollback track.

</details>

<details>
<summary><strong>Release v1.14 (2026-12-30 · Prep Tool v1.3.8)</strong> — Full 0-Permissive SELinux Enforcing · 16 GB RAM Plus Display Fix · Home Closing Animation Fix · Prep Tool v1.3.8 (TB322FC Rollback-0 Reset)</summary>

#### Both devices
- **True 0-Permissive SELinux Enforcing:** Switched to on-device `secilc` compiled policy with Android 17 `platform_app_all`/`priv_app_all` rules — `0` permissive domains, `+0` strict neverallows, and `0` unlabeled files.
- **Settings `SE for Android status` = Enforcing:** Settings → Software info now accurately displays `Enforcing` (`SEPF_SM-X840_17_0001` / `SEPF_SM-X940_17_0001`).
- **Self-Cleaning Enforcing KernelSU OTA Guard:** Automatically installs temporary hooks only during OTA under Enforcing and deletes them immediately after module restore.
- **Fixed 16 GB Model RAM Plus Display Bug (`SmartManager_v5` + `oneui-sehbt`):** RAM Plus already worked on both 12 GB and 16 GB models, but 16 GB units misdisplayed physical RAM as `12 + ? GB`; fixed via live `/proc/meminfo` detection so 16 GB models accurately show `16 + ? GB (18/20/22/24 GB)` (12 GB display and real `0 GB` OFF preserved).
- **Fixed Pinned Hotseat Icon Duplicate During App → Home Animation (`TouchWizHome_2017` `DockMatch`):** Added a hidden-icon state guard so the original bottom-docked slot stays hidden while the closing app animates back into place.

#### PC Tool (`OneUI_Prep_Tool v1.3.8`)
- **Official `TB322FC` (Y700 4Gen) Locked RPMB Rollback Index 0 Reset:** Just like `TB520FU`, prevents future bootloops or OTA failures caused by rollback-index mismatches when moving from higher-SPL ROMs — resets RPMB rollback index to 0 via transactional `polygraphene` TWRP + `lapiSwitch` (`0x0CD0`) with bootloader lock preserved, `NO-WIPE` compatibility, and automatic original GPT/recovery restore.
- **`v1.3.6 → v1.3.8` Step-by-Step Zen Wizard & Dark Glass UX:** 4-card home hub, automatic per-device firmware/label switching, 7 dark glass accent themes, KO/EN toggle, and Windows 11 150% DPI combo popup fix.
- **Diagnostics, Rollback Guards & Backup Reliability:** Non-root `TB520FU` read-only Fastboot rollback probe, EDL 0-byte preflight guard, LAN TCP-first Full backups (preventing USB 2.0 hub disconnects), and 30-day rotating session logs.
- **Automatic Pre-Flash Critical Partition `.7z` Backup:** Prep Tool never modifies critical partitions (18 partitions including `persist`, `devinfo`, `proinfo`, and `spunvm`), but as an extra safety net it automatically backs them up read-only before EDL flashing and saves a ~1 MB compressed `.7z` archive (automatically skipped if that tablet is already backed up).
- **28 Audit-Driven P0/P1 Hardening Fixes:** Modal target-drift blocking, atomic staged launcher/app-data restore, storage-only restore isolation, and 7-Zip pipe drain (`355/355` automated tests PASS).

> **v1.13 → v1.14 · Single unified Stock/KSU Delta OTA**  
> TB322FC `27.94 MiB` · TB520FU `27.95 MiB`  
> Preserved components include `/product` · `/vendor` · `/odm` · `framework.jar` · `services.jar` · `SecSettings` · `SystemUI` · `knoxsdk.jar` · `LenovoPenKB`. `TB520FU` stays on the `2026-08` rollback track.

</details>

<details>
<summary><strong>Release v1.13 (2026-12-28 · Prep Tool v1.3.6)</strong> — Native Wireless DeX (3-Mode Coexistence) · Smart View/Wireless DeX Reconnect Fix · Ghost Empty Desktop 1/2+ Leak Fix · TB322FC WFD SM8750P 14.68 Mbps Fix · System Sound Re-Tuning</summary>

- **Common (Minimal-Invasion `/system` + `/system_ext` · `/product`, `/vendor`, `/odm`, `framework.jar`, `knoxsdk.jar`, `LenovoPenKB` &amp; `persist` 100% Untouched):**
  - **Fixed Smart View &amp; Wireless DeX Reconnection Stall (`services.jar` `WfdRecovery`):** Added safe-state `WfdRecovery` in `WifiDisplayController` to clear stale P2P persistent groups only upon verified P2P formation failure (`62/62` JVM tests PASS), ensuring reliable repeated reconnection after screen-off or session disconnect.
  - **Enabled Native Wireless DeX &amp; 3-Mode Coexistence (`SecSettings.apk` + `TouchWizHome_2017.apk`):** Exposed the native **"Connect wirelessly"** button and Quick Panel DeX mode selector in Settings → Connected devices → Samsung DeX via a 1-line DP gate in `SecSettings` (`classes3.dex`) and 1-line gate in `TouchWizHome_2017` (`classes2.dex`, stock launcher UI 100% preserved). Wired DP DeX, Wireless DeX, and Standalone DeX coexist cleanly.
  - **Eliminated Ghost Empty `Desktop 1/2+` Recents Leaks (`SystemUI.apk` `classes4.dex`):** Bypassed unwanted internal `Display #0` desk auto-creation during external Wireless/Wired DeX connect (`DesktopDisplayEventHandler.handlePotentialReconnect`), removed stale `closingTasks` from `DisplayDisconnectTransitionHandler.hasDeskTasks`, and added single-transaction empty desk removal upon exiting Standalone DeX (`exitDefaultDisplayDesktopWindowing` / `exitDesktopModeFromHome`, `591/591` JVM tests PASS) while preserving desks with active/minimized apps.
  - **Restored `TB322FC` (`SM8750P`) WFD HEVC/4K/14.68 Mbps Allowlist (`/system/lib64/libremotedisplay_wfd.so`, 6 bytes):** Fixed `SM8750P` missing from Samsung's `"sm8750"` exact-match chip sets by replacing unused `s5e9925` → `sm8750p` (`0x4a2e7..0x4a2ec`, Unicorn ARM64 `23/23` PASS), raising `TB322FC` 5GHz 1080p max bitrate from `10.49 Mbps` → `14.68 Mbps` (+40%) and restoring HEVC/WQHD/4K support on compatible TVs (`TB520FU` `sm8650` 100% preserved).
  - **System Sound Speaker Re-Tuning (`/system/etc/situation_audio_policy_volumes_sec.xml`):** Adjusted `AUDIO_STREAM_SYSTEM` speaker attenuation curves based on live listening (`TB322FC` `+6.5 dB`, `TB520FU` `+2.5 dB`, preserving `s0=0` and non-system/USB headset curves).
  - **💡 PC Tip (`scrcpy` / `escrcpy` Strongly Recommended):** Unless you specifically need Wireless DeX/Smart View on a standalone monitor or TV without a PC, on a PC we strongly recommend **`scrcpy`** (or **`escrcpy`** for a GUI). Windows 11 Miracast is protocol-capped at `1920×1080 @ 30fps`, whereas `scrcpy`/`escrcpy` delivers dramatically sharper native resolution, higher bitrate, high frame rate, and ultra-low latency.
  - **Local Delta OTA:** Upgrade from `v1.12` with a single `v1.12 → v1.13` Delta OTA (`96.94 MiB` / `89.15 MiB`, Stock &amp; KernelSU unified, including one-shot `PackageCacher`/ART cache invalidation and stale `SystemUI/oat` removal).
- **PC Tool (`OneUI_Prep_Tool v1.3.6`):**
  - **`OneUI_Prep_Tool v1.3.6` Full UI/UX Remake:** Introduced the dark glassmorphic design (7 rotating accents), beginner scenario hub (First Install WIPE / Update NO-WIPE / Direct EDL / Tools), automatic One UI Home/Quick Panel detection, `/sdcard` large-folder exclusion dialog with `Android` folder protection, and persistent settings (`191/191` automated tests PASS).

</details>

<details>
<summary><strong>Release v1.12 (2026-12-27)</strong> — Vividness Slider Color-Temp/Gamut Fix · Official Samsung Tablet System Sound Attenuation Curves · Google Play System Update (Mainline) fs-checkpoint Fix</summary>

- **Common (Minimal-Invasion `/system` Only · `/product`, `/vendor`, `/odm`, `framework.jar`, `SecSettings`, `SystemUI`, `TouchWizHome`, `LenovoPenKB` &amp; `persist` 100% Untouched):**
  - **Fixed Display Vivid Mode → Advanced Settings → Vividness (Steps 1/2/3) Color-Temp Flip &amp; Gamut Expansion (`services.jar`):** Pinned Vivid SDR output to calibrated **`DISPLAY_P3` `(9, 0)` (`SDM gamut 12 / intent 1`)** across all 3 steps (eliminating the step 1/3 warm vs step 2 cool `renderIntent=257` jump), composed `ColorMatrixApplier` neutral-white gamut expansion `E(0/1/2)` with live `SettingsObserver` refresh, and restored explicit `(0, 0, 301)` Natural reset. Verified on both tablets with custom RGB offsets and zero Eye Comfort double-expansion.
  - **Restored Official Samsung Tablet System Sound Volume Curves (`libaudiopolicyenginedefault.so` 7-byte patch + Tablet Donor XMLs):** Patched 7 bytes in `libaudiopolicyenginedefault.so` (`/vendor/etc → /system/etc` + `0x2c1b0` `cbz w21` HIDL `VolumeGroups` guard) and added official Samsung tablet donor XMLs (`TB322FC` = `SM-X840`, `TB520FU` = `SM-X940`) at `/system/etc/situation_audio_policy_volumes_sec.xml` (`20/20` situations, `48/48` device curves, `14/14` ordinary VolumeGroups byte-identical), fixing overly loud charging, lock/unlock, touch, and keyboard sounds at minimum step without touching `/vendor`.
  - **Fixed Google Play System Update (Project Mainline) Stuck at `2026-06-01` After Reboot (`/system/bin/apexd` 8-byte patch):** Aligned 4 shifted native `BpVold` checkpoint transaction IDs (`supportsCheckpoint 77→62`, `needsCheckpoint 67→53`, `needsRollback 68→54`, `abortChanges 70→56`) between Samsung `/system/bin/apexd` and Lenovo `/system/bin/vold`. Live-verified on both `TB322FC` and `TB520FU` advancing `com.google.android.modulemetadata` from **`2026-06-01S+` → `2026-11-01S+`** (4/4 trains, 25/25 APEX modules activated, Verified Boot Green, Widevine L1, 0 crashes/AVC).
  - **Local Delta OTA:** Upgrade from `v1.11` with a single `v1.11 → v1.12` Delta OTA (`10.80 MiB` / `10.80 MiB`, Stock &amp; KernelSU unified). *(YouTube Live Chat/PIP high refresh rate was confirmed identical to stock Galaxy Z Fold 8 Ultra One UI 9.0 behavior and intentionally kept untouched to preserve PIP smoothness.)*

</details>

<details>
<summary><strong>Release v1.11 (2026-12-27 · Prep Tool v1.3.5)</strong> — Official AP602U Barrel Double-Tap (0x0c0601) Support · One-Shot NO-WIPE PackageCacher Guard · OneUI_Prep_Tool v1.3.5 Windows QUD Sahara HELLO Fix</summary>

- **Common (Minimal-Invasion `/system` Only · `/product`, `/vendor`, `/odm`, `framework.jar`, `services.jar`, `SecSettings`, `SystemUI`, `TouchWizHome` &amp; `persist` 100% Untouched):**
  - **Official `AP602U` (`Lenovo Tab Pen Pro 2`) Barrel Capacitive Double-Tap (`0x0c0601` / `pen_double`) Support (`LenovoPenKB 1.0-r30`):** Verified on live `AP602U` hardware that double-tapping the barrel emits `MSC_SCAN 0x0c0601` (`F14=327` / `pen_double`) independently of Squeeze and Tail. Exposed **Barrel Touch → Barrel Double-Tap** in `LenovoPenKB 1.0-r30` so all three gestures (**Squeeze + Barrel Double-Tap + Tail**) can be configured and used simultaneously (signed with permanent `CN=OneUI9 PenKB Release` key; zero impact on `AP600U`/`AP500U`/`AP501U`; keep Air Remote OFF when using barrel double-tap while writing).
  - **One-Shot `NO-WIPE` `PackageCacher` Invalidation Guard (`oneui_app_pins.sh --ota-post-fs`):** Added a symlink-safe one-shot guard at `on post-fs-data` (before `PackageManagerService` starts) that clears `/data/system/package_cache/*/LenovoPenKB-*` once whenever `ro.oneui.port.version` bumps, guaranteeing clean `LenovoPenKB` upgrades across Stock, KernelSU, `NO-WIPE`, and `WIPE` installs. Live-verified via native `v1.10 → v1.11` `0.53 MiB` Delta OTA on both `TB322FC` and `TB520FU`.
- **PC Tool (`OneUI_Prep_Tool v1.3.5`):**
  - **Fixed Windows Qualcomm USB Driver (`qcwdfser.sys`) `Sahara HELLO` Timeout Failure:** Implemented Qualcomm QDL PR #246 proactive Sahara recovery (speculative `HELLO_RSP`, `CMD_READY` → `SWITCH_MODE(0)`, and already-in-Firehose XML drain detection) for PCs/USB controllers where QUD drops the initial `SAHARA_HELLO_REQ`. Verified on live `TB322FC` (`SM8750`) &amp; `TB520FU` (`SM8650`) hardware plus `113/113` unit tests.
- **Additional User-Feedback Audits Confirmed Working:** Samsung Notes pen-button eraser detailed options (area size, highlighter-only, tape-only) and `TB322FC` dual USB-C ports (bottom &amp; side tested with USB-C Xbox controller) were verified working normally on live hardware.

</details>

<details>
<summary><strong>Release v1.10 (2026-12-26)</strong> — Full 165/144Hz App→Home &amp; Recents Gesture Fix · Flashlight Step-5 Crash Fix · Game Volume 4B Fix · Smooth Low-End Manual Brightness · Adaptive 3-Period &amp; 60fps Settle · System Stereo · Stylus 2-Slot Coexistence · Wi-Fi QR Fix · Battery Spec Fix · USB-C DP/HDMI Audio</summary>

- **Common (Minimal-Invasion `/system` + 1 Zero-Process Static RRO · `/vendor`, `/odm`, `framework.jar`, `SystemUI`, `TouchWizHome`, `SecSettings` &amp; `persist` 100% Untouched):**
  - **App→Home / Recents Gesture >120Hz Half-Rate Throttle Fix (`/system/bin/surfaceflinger`, zero-cave in-place `High`-only patch):** Fixed the hardcoded `120.0f` upper cap in `RefreshRateSelector::getFrameRateOverrides` strictly for `FrameRateCategory::High` (`0x382fc0..0x382fe4`, verified across 3.4M float32 values with zero `Low`/`Normal` regression). Restores full **`165.0 fps (6.06 ms)` on `TB322FC`** and **`144.0 fps (6.94 ms)` on `TB520FU`** while preserving mixed-UID `Normal`/`Low` power savings, `30Hz` idle drop &amp; untouched `TouchWizHome_2017.apk` signature.
  - **Quick Panel Flashlight Brightness Slider Step-5 SystemUI Crash Fix (`/system/bin/cameraserver`, 28B patch):** Samsung `SystemUI` assumes `strengthMaximumLevel = 5` and sends `torchStrength = 5`, causing Lenovo's `maxLevel = 4` Camera HAL to throw unhandled `ILLEGAL_ARGUMENT (-22)` that crashes `SystemUI` (screen black flash + torch off). A 28B clamp at `AidlDeviceInfo3::turnOnTorchWithStrengthLevel` (`0x19d264` + `.text` padding `0xd2fc0`) caps `w1 = min(w19, mTorchStrengthMaxLevel)` before HAL invocation, eliminating the crash across all 1–5 slider steps with `SystemUI.apk` &amp; `/vendor` untouched. *(Note: Lenovo's stock vendor Camera HAL outputs a fixed physical torch current, so moving steps 1–5 stays safely lit without crashing, while physical LED brightness remains constant per stock hardware/HAL behavior.)*
  - **Game Audio Volume-Slider Crackling &amp; Latency Fix (`/system/lib64/libaudiopolicymanagerdefault.so`, 4B patch):** Eliminated dead Samsung-only `volumeDevice`/`volumeIndex`/`volumeStreamType` parameters rejected 100% by Lenovo QTI HAL that stalled `PRIMARY|FAST` game audio by ~18 ms per fine-volume tick (`0x0f8c88: b 0xf9048`). Live 25Hz sweep drift dropped from **`+188.6 ms` to `+0.15 ms` (`TB322FC`) / `0.03 ms` (`TB520FU`)** and FastMixer overruns `392 → 0`, preserving full 0–150 software gain, mute, Dolby Atmos &amp; BT Dual Audio.
  - **Smooth Low-End Manual Brightness Perceptual Curve (`services.jar` `DisplayDeviceConfig`, 256-pt spline):** Applied an idempotent 256-point hybrid curve `g(f) = 0.08·f + 0.92·f²` fixing the linear-on-linear 0–4% cliff (`TB322FC` 1→17 +1,600% → `[1,2,3,5,7,8,10,12,14,17,19]`; `TB520FU` 2→11 +450% → `[2,3,4,5,6,6,7,8,9,11,12]`) uniformly across Quick Panel, Settings, OHO+ &amp; 3rd-party sliders while keeping auto-brightness nits (`<0.02 nits`) and peak 750/650 nits invariant.
  - **Adaptive 165/144Hz 3-Period SF Pipeline, 1000ms Swipe Continuity &amp; 60fps Video 60Hz Settle Fix (`/system/bin/surfaceflinger` + `/product/etc/build.prop` + `/system/etc/init/zz_oneui_display.rc`):**
    - Raised `/product/etc/build.prop` `ro.surface_flinger.set_touch_timer_ms` from `550ms` → **`1000ms`** and synced `surfaceflinger` `mTouchControlTimer` (`0x52811c`) from `250ms` → **`1200ms`** (`200ms` safety buffer), eliminating mid-reading LCD mode-switch hitching while keeping 60fps video `60.0 Hz` settle and `30.0 Hz` idle drop (0 mAh deep sleep) fully intact.
    - Applied per-device `/vendor`-free `on post-fs-data` SF durations: **`TB322FC` (`165Hz`): `9.50 / 8.00 ms` (`17.50 ms < 3T=18.18 ms`)** and **`TB520FU` (`144Hz`): `10.33 / 10.00 ms` (`20.33 ms < 3T=20.83 ms`)**, achieving true 3-period (`3T`) pipelines on both panels (`TB322FC` `slow_drag 163.64 fps · fast_fling 165.02 fps`; `TB520FU` `fast_fling 144.00 fps · 0.00% 2+ skips`).
  - **Settings → Connections → Wi-Fi Top-Right QR Scan Button Fix (`services.jar` `ActivityStarter$Request` fallback):** Redirects unresolved (`resolveInfo == null`) system-UID Wi-Fi QR scan intents targeting disabled `com.sec.android.app.camera` to One UI's built-in `WifiDppEnrolleeActivity` (Camera 0 + ZXing auto-connect) with zero `SecSettings.apk` modification and zero hot-path overhead.
  - **System Sound / Notification Single-Speaker Fix (`/system/bin/audioserver`, 4B patch):** Patched `DualSpeakerOutConfig::getMonoMixMode()` at `0xb7c38` (`mode 3 → 0`) for full stereo system/notification audio (Accessibility Mono `mode 2`, balance, Dolby Atmos, BT &amp; `Widevine L1` unaffected).
  - **Stylus Eraser Filter (`AP602U` &amp; 4 Lenovo Pens) ↔ OHO+ / Accessibility / MultiControl 100% Coexistence (`services.jar` 2-slot chaining):** Preserves stock `mInputFilter` for external apps, adds dedicated `mOneUiStylusFilter` with `F → Stylus` `event.copy()` chaining, 0-hop non-stylus fast path, and `onUninstalled()` stuck-state fix.
  - **Settings → About Tablet → Battery Capacity Fix (`/product/overlay/OneUiBatteryProfileOverlay.apk`, zero-process static RRO):** Overrides the inherited Tab S11 `power_profile.xml` (`8400 mAh`) with each tablet's actual BMS hardware capacity (**`7600 mAh`** on `TB322FC`, **`10200 mAh`** on `TB520FU`) with zero running processes (`hasCode=false`) and zero `framework.jar`/`SecSettings.apk` changes.
  - **USB-C DP/HDMI External Display Audio Output (`services.jar` `OneUiQcomDpAudioObserver` + `TB322FC` PAL XML bind-mount):** Replaced the missing Qualcomm `soc:qcom,msm-ext-disp` detection in One UI `WiredAccessoryManager` with a **100% kernel Netlink `UEventObserver`** (zero polling, dynamic `controller=X;stream=Y` mapping, zero idle overhead) plus a `/vendor`-untouched 1-line `PAL_DEVICE_OUT_HDMI → DISPLAY_PORT-RX-0` bind-mount on `TB322FC` (`TB520FU` stock already matches `DISPLAY_PORT-RX`). Enables One UI DeX's native **"Play audio on connected display"** ON/OFF switch with instant hardware switching between monitor speakers and internal tablet stereo speakers (`SecSettings.apk` untouched, 0 SELinux AVCs).
- **Evaluated &amp; Intentionally Unchanged:**
  - **`aptX Adaptive` native ROM integration:** Declined for non-root ROM integration because `oneui_libbluetooth_jni_v14.so` lacks the codec implementation and requires 19 runtime C++ hooks/vtable synthesis/HCI VSC rewriting that would jeopardize `v1.7` Dual Audio/LDAC/LE Audio &amp; APK signature integrity (vendor ADSP/BT NVM untouched; rooted users may optionally use MIT `GalaxyCodecTools`).

</details>

<details>
<summary><strong>Release v1.9 (2026-12-25)</strong> — TB520FU Non-Root Play Integrity Persist Independence · Native Eye Comfort Shield Fix · TB520FU Indoor Auto-Brightness Alignment</summary>

- **Common:**
  - **Native Eye Comfort Shield (Blue Light Filter) Fix (`OneUiEyeComfortOverlay.apk`):** Restored the 10 missing `config_ColorMatrix_RGB_Values*` (7000K→2300K) lookup tables via a zero-code static RRO (`/product/overlay/OneUiEyeComfortOverlay.apk`, `priority=100`). Color temperature and strength sliders work natively with zero impact on Vivid RGB, Natural screen mode, auto-brightness, or `Widevine L1`.
  - **Hardened Non-Root Play Integrity Lookup (`framework.jar` `OneUiSamsungIdentity`):** Checks `ro.oneui.vendor.fingerprint` first and falls back to `ro.vendor.build.fingerprint` (`TB322FC` static `/vendor/build.prop` fallback preserved 100%).
- **YogaPad Pro 12.7 (`TB520FU`):**
  - **Eliminated `persist/fingerprint.txt` Dependency for Non-Root Play Integrity:** Added `ro.oneui.vendor.fingerprint=Lenovo/TB520FU/TB520FU:17/CQ2A.260712.001/ZUI_18.5.10.037_260929_ROW:user/release-keys` to `/system/build.prop` so users coming from PixelOS / `17.5.10.096` / CN ZUI pass `3/3 STRONG` and Play Protect Certified automatically without touching `persist` or `/vendor`.
  - **Aligned Indoor Auto-Brightness With Y700 (`TB520FUBrightnessV2Overlay.apk` + 1-Time Boot SBS Reset):** Raised indoor auto-brightness curve (`100/180/400 lux → 145/180/215 nits`, ~`205 nits` at `334 lux`) with a one-time `cmd display reset-brightness-configuration` seed so `NO-WIPE` upgrades adopt it immediately while keeping dark-room `0/5 lux` (`14/22 nits`), manual scaling, 650 nits panel cap, and the `2026-08-05` rollback track intact.
- **Audit / Known-Issue Notes:** Verified Dolby Atmos DSP (`DlbDap2Process::process()`) is already active on both devices (no invasive `audioserver` preload needed). For `AP602U` pen eraser, assign eraser to double-tap/tail in Pen Settings or hold squeeze while writing with Samsung Notes *Use S Pen button to erase* ON & Air Remote OFF; a known conflict/stuck-state bug when another `InputFilter` (One Hand Operation+, Accessibility, MultiControl) takes over the single filter slot has been confirmed and is scheduled for a 2-slot transparent chaining fix in `v1.10`.

</details>

<details>
<summary><strong>Release v1.8 (2026-12-23)</strong> — Native Non-Root Play Integrity 3/3 STRONG &amp; Play Protect Certified · Secure Folder / Work Profile / Samsung Health / Samsung TV Plus · Smart View · Wi-Fi / Battery SOH / Dolby / Stability</summary>

- **Common:**
  - **Native Non-Root Play Integrity `3/3 STRONG` &amp; Play Protect Certified:** Aligns hardware vendor identity dynamically inside `com.google.android.gms` and `com.google.android.gms.unstable` only (no root, PIF, TrickyStore, or external keybox required; all other apps keep `SM-X840`/`SM-X940`). See [technical notes](https://xoey0814.github.io/OneUI9-Lenovo-Unofficial/?tab=pi&lang=en). *(Important for rooted users with `PlayIntegrityFix` / `AlwaysStrong` / `TEESimulator` / `TrickyStore`: disable or remove those modules and reboot, then clear app data for both `Google Play services` and `Google Play Store` and relaunch Play Store to confirm Certified & `3/3 STRONG`.)*
  - **Native Secure Folder (`User 150+`), Work Profile, Samsung Health &amp; Samsung TV Plus:** Works natively without root/KnoxPatch while keeping store updates intact. *(Hardware TEE/VaultKeeper/SAK-dependent services—Samsung Pass, Wallet, Auto Blocker, Secure Wi-Fi, Gallery Private Album—remain excluded.)*
  - **Smart View (Wireless Display / Non-HDCP Miracast):** Added `wlan.wfd.hdcp=disable` for external Miracast displays (verified on Windows 11 Wireless Display with zero impact on `Widevine L1` / `HDCP-2.3`). *(Second Screen works normally; Wireless DeX is excluded—`scrcpy` desktop mode recommended.)*
  - **Samsung Wi-Fi State &amp; Traffic Stats (`semwifi-service.jar`):** Restored `SemClientModeImpl` `ConnectedState` and eliminated ~60/min `mSemTrafficStats is null` errors.
  - **Kernel Battery `SOH` Sync &amp; Exception Cleanup (`services.jar`):** Wired `/sys/class/power_supply/battery/soh` into `mSavedBatteryAsoc` / Android prop 10 / Samsung prop 107 and fixed `BattUtils` empty-node `NumberFormatException` (80% charge limit &amp; `TB520FU` pen Doze fix preserved).
  - **KmxService PIN-Change Crash Guard &amp; Log Cleanup:** Guarded `FabricCryptoLib.jar` to prevent background `KmxService` crashes when changing PIN (`KmxService.apk` signature untouched), and silenced unsupported `StorageManagerService` F2FS `Slog.wtf` and `HyPer` HAL missing logs.
- **YogaPad Pro 12.7 (`TB520FU`):** Aligned `stage_policy.conf` (`STAGE_EFFECT_DOLBY_PROXY:lazy`) to eliminate Dolby Atmos HIDL parameter errors during audio playback (`2026-08-05` rollback track, Goodix fingerprint, `/odm`/`/vendor`/`vendor_boot`/`dtbo` untouched).

</details>

<details>
<summary><strong>Release v1.7 (2026-12-23)</strong> — 2-Layer OTA Safe-Merge Guard · Samsung Dual Audio & BT Codec Overhaul · 4-Model Stylus & 120Hz VRR Lock · FolioCover Guard · Post-OTA ART Auto-Optimization</summary>

- **Common:** Added **2-Layer OTA Safe-Merge Guard** (auto-pauses active KernelSU modules before OTA reboot and auto-restores them after Virtual A/B merge with 1 automatic restore reboot — **2 reboots total for rooted devices with active modules, 1 reboot for non-root/no-active-module devices**, with clear in-UI notice in `Software update`); **resolved Samsung Dual Audio & Bluetooth codec issues** (Buds4 Pro/LDAC/AAC/SBC/LE Audio, Dual↔Solo switch silence/SBC lock/YouTube fast-skip via `keep_dual_playing` fix, boot-time AAC VBR/QTI dualmode prop hardening); **4-model stylus & Adaptive refresh fixes** (`AP501U` button routing, `AP600U` Air Remote double-tap vs slide split, `PenRefreshBridge` 120Hz lock during stylus activity, `AP602U` tail Hold-to-Erase option & Air Remote default OFF via `Settings.Global`); added `FolioCover` 400ms Hall debounce guard, **one-shot post-upgrade ART optimization** (auto-cleans `170–346 MB` orphaned `.staged` caches + compiles 5 core packages to `speed-profile`), legacy dead-file cleanup, and passed 10-min active + 10-min deep-sleep (`0 mAh`, 0 crashes/ANRs/tombstones) validation on both devices.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** Patched QTI AIDL Audio HAL (`libaudiohal@aidl.so` SW A2DP partial-write handling) & QTI BT AIDL session to eliminate Dual Audio static noise and silence.
- **YogaPad Pro 12.7 (`TB520FU`):** Added dedicated `btaudio_offload_if.so` & `libbluetooth_audio_session_aidl_qti.so` bind-mount fixes for clean Dual Audio playback while keeping `/odm`, `/vendor`, `vendor_boot`, and `dtbo` 100% untouched.

</details>

<details>
<summary><strong>Release v1.6 (2026-12-21 · Prep Tool v1.3.3)</strong> — 4-Model Stylus & Air Remote · YogaPad Pen Standby Drain Fix · Online OTA Check & Slot Guard · Y704 NTFS SD & GPU DVFS</summary>

- **Common:** Unified 4-model Lenovo stylus support (`AP500U`/`AP501U`/`AP600U`/`AP602U`) with real `AP602U` hardware tuning (pencil haptics, squeeze/tail gestures, Air Command, Air Remote for media/camera/slides/Shorts) and full Samsung Notes / StarNote / Flexcil button & Hold-to-Erase compatibility; hardened Virtual A/B OTA (~4s merge), on-demand "Check for updates" button (GitHub `ota.json`), base-version & inactive-slot mismatch pre-OTA guard; fixed boot auto-rotate sensor stall, Magnifier deep-sleep crash, `SvcAgent` boot crash, Home Up 85% & 3-button taskbar clipping, factory reset BCB fallback, Windows Phone Link landscape mode, and Wi-Fi tablet location fallback.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** Native external microSD NTFS support, GPU DVFS optimization (`1100/900/607 MHz` `IPerf2`), Game Mode scaling protection & `PanelReturn`, manual BLE pen scan UI & native Air Command.
- **YogaPad Pro 12.7 (`TB520FU`):** Critical fix for fake wireless-charging (`wls_tx`) state while pen is attached that blocked Doze and caused standby battery drain (verified `0 mAh` in 10-min deep sleep); automatic `vbmeta` slot sync guard & Qi BLE auto-pairing fallback.
- **PC Tool (`OneUI_Prep_Tool v1.3.3`):** 1-click locked `fastboot oem clearindex` (~8ms) for `TB520FU` (EDL+TWRP fallback kept), accurate rooted-but-ungranted Shell (`UID 2000`) backup prompt (Official & spoofed KernelSU, zero false positives), USB-C 3.0+ speed benchmark fix, and old-version / inactive-slot mismatch detection recommending 1-time Full EDL (`NO-WIPE`).

</details>

<details>
<summary><strong>Release v1.5 (2026-12-16 · Prep Tool v1.3.1)</strong> — Local OTA Bootloop Fix · Native Folio Cover · Fixed-Mode Per-App RR · Larger Home/Dock Icons · YogaPad Rollback-0 Reset</summary>

- **Common:** 3-layer Local OTA fix (Pre-reboot Dexopt + checkpoint + RescueParty neutralization — clean ~20s single reboot); native Samsung Folio Cover settings under `Advanced features → Accessories`; per-app refresh rate in Fixed mode + smoother Adaptive transitions (`0 mAh` 10-min deep sleep); +14–15% larger default Home/Dock icons with landscape & Home Up 1:1 sync; future-proof BT audio policy.
- **YogaPad Pro 12.7 (`TB520FU`):** `OneUI_Prep_Tool v1.3.1` automatic RPMB rollback-0 reset (`lapiSwitch` GPLv3) for locked higher-SPL devices (PixelOS / newer ZUI); initial `AP602U` BLE GATT, haptics & thumb double-tap improvements.

</details>

<details>
<summary><strong>Release v1.4 (2026-12-15)</strong> — BT Game Audio & AAC/LDAC · Dolby Atmos · External Monitor & DeX Touchpad · Game Booster FPS · Unified YogaPad OTA</summary>

- **Common:** Fixed BT game audio silence/crackling and restored AAC/LDAC; restored Dolby Atmos (`eac3-joc`); fixed USB-C DP external display scaling (4K 60Hz / QHD & FHD 120Hz) and DeX touchpad cursor; fixed Vivid advanced color flicker; restored Game Booster live FPS; pure-black Game View margins; hid blocked Device Care in Play Store; added 30-min/Never screen timeout.
- **YogaPad Pro 12.7 (`TB520FU`):** Unified PRC+ROW Delta OTA (fixed v1.2→v1.3 loop); fixed 1-sec stylus charging popup flicker & initial `AP602U` support.

</details>

<details>
<summary><strong>Release v1.3 (2026-12-14 · Prep Tool v1.2.7)</strong> — Zero-LSPosed Native Build · Gallery AI · Deep Doze Optimization · Unified Pen/Display Settings · Second Screen</summary>

- **Common:** All features built natively without LSPosed/root; fixed clean-flash USB MTP & debugging; improved BT/LDAC/multipoint; restored all 4 Gallery AI modes; major Deep Doze standby optimization; unified Pen/S-Pen/External Display settings; fixed Windows Second Screen; initial Home/Dock sync & Game Booster telemetry.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** Fixed video pause-resume freeze; restored microSD in Samsung My Files; tap-outside to close Lenovo Game Panel.
- **YogaPad Pro 12.7 (`TB520FU`):** Built-in Tab Pen Pro haptics/sound/gestures & keyboard mapping; extra standby drain cleanup; preserved Aug 2026 SPL track.

</details>

<details>
<summary><strong>Release v1.2 (2026-12-10)</strong> — PIN Lockout Fix · Game Booster & Performance Modes · All-App Dual Messenger · Pen 120Hz · Wi-Fi 6E</summary>

- **Common:** Fixed PIN/password change lockout; restored Samsung Game Booster; unlocked Dual Messenger for all apps/games; auto 120Hz stylus mode; fixed Vivid RGB white balance; improved game audio, `scrcpy`, and KR/6GHz Wi-Fi.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** Fixed Lenovo Performance Modes (4.32 GHz), Performance Monitor crash, and 21:9 Ultrawide scaling.
- **YogaPad Pro 12.7 (`TB520FU`):** Fixed low-light accidental touch popups, Quick Share, Bixby audio, Right-Alt key toggle, and verified bypass charging.

</details>

<details>
<summary><strong>Release v1.1 (2026-12-09 · Prep Tool v1.2.6)</strong> — MTP Without USB Debugging · Bypass Charging · Clear ZUI 60% Cap</summary>

- **Common:** Fixed PC MTP disconnects/locks with USB Debugging OFF; overhauled bypass charging; auto-cleared legacy ZUI 60% charge cap; `Prep Tool v1.2.6` USB 3.0/LAN enforcement.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** Fixed Lenovo Game Assistant UI alignment.
- **YogaPad Pro 12.7 (`TB520FU`):** Initial `AP600U` stylus & keyboard language-key support.

</details>

<details>
<summary><strong>Release v1.0 (2026-12-08 · Initial Release · Prep Tool v1.2.5)</strong> — Verified Boot Green · Widevine L1 · Unified Local OTA · Fast Boot</summary>

- **Common:** Locked Bootloader (`Verified Boot Green`), Widevine L1, SELinux Enforcing, unified Stock/KSU local OTA, `OneUI_Prep_Tool v1.2.5`, ~20s boot fix, Face Unlock, ZuiCamera, real RAM Plus, 30Hz idle drop, gestures, SD/OTG, SMB3.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** `SM-X840` alignment, stock 750-nit brightness curve, hotseat RRO, Hall-sensor folio cover.
- **YogaPad Pro 12.7 (`TB520FU`):** `SM-X940` alignment, working Goodix side fingerprint sensor, stock 650-nit 144Hz brightness curve, PRC/ROW dual region.

</details>

</details>

---

## Open Source Credits

| Project | License | Role |
|---|---|---|
| [LTBox](https://github.com/miner7222/LTBox) (`miner7222`) | GPL-3.0 | EDL 6-LUN flashing & `persist` protection design/compatibility for `OneUI_Prep_Tool` |
| [Qualcomm QDL](https://github.com/linux-msm/qdl) (`linux-msm`) | BSD-3-Clause | Sahara HELLO proactive recovery protocol reference (PR #246) in `edl_flasher.py` |
| [DynoBox](https://github.com/miner7222/DynoBox) (`miner7222`) | Apache-2.0 | 6-LUN dynamic `super` partition repacking & `dynobox-manifest.json` pipeline |
| [lapiSwitch](https://github.com/corrupt3904/lapiSwitch) (`corrupt3904` / `miner7222`) | GPL-3.0-or-later | `TB520FU` & `TB322FC` RPMB rollback index 0 reset engine |
| [TWRP for TB520FU](https://github.com/lenovo-sm8650/android_device_lenovo_TB520FU-twrp) (`lenovo-sm8650`) | GPL-3.0 | Official recovery image used during `TB520FU` rollback reset |
| [TWRP for TB322FC](https://github.com/polygraphene/android_device_lenovo_TB322FC/releases/tag/2026-04-04-2-23979413496) (`polygraphene`) | GPL-3.0 | Official recovery image used during `TB322FC` transactional EDL+TWRP rollback reset |
| [android_hardware_lenovo](https://github.com/lenovo-sm8650/android_hardware_lenovo) (`lenovo-sm8650`) | Apache-2.0 | Lenovo stylus GATT/haptics, keyboard & folio bridge reference |
| [android_device_lenovo_TB520FU](https://github.com/lenovo-sm8650/android_device_lenovo_TB520FU) (`lenovo-sm8650`) | Apache-2.0 | `TB520FU` stylus keylayout, haptics & device tree reference |
| [KnoxPatch](https://github.com/salvogiangri/KnoxPatch) (`salvogiangri`) | GPL-3.0 | Native Secure Folder, Work Profile, Samsung Health & Smart View (`wlan.wfd.hdcp`) patch reference |
