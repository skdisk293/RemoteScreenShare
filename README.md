# RemoteScreenShare

동의 기반 Android 화면 공유 프로젝트입니다. 대상 기기 사용자가 앱을 직접 열고 **화면 공유 시작**을 누른 뒤 Android 시스템 화면 캡처 권한을 허용해야 합니다. 앱에는 공유 중지 버튼이 있으며, 몰래 실행하거나 권한을 우회하지 않습니다.

## 현재 단계
- Android 앱 기본 프로젝트 및 GitHub Actions APK 빌드 구성
- Android 시스템의 MediaProjection 동의 화면을 통한 공유 세션 시작
- 공유 중 알림과 앱 내 중지 기능
- **아직 PC로 영상을 전송하거나 원격 터치를 전달하지 않습니다.** 다음 단계에서 WebRTC 시그널링/뷰어와 사용자 동의 기반 접근성 제어를 연결해야 합니다.

## 빌드
GitHub 저장소의 **Actions** 탭에서 `Build Android APK` 워크플로를 실행하거나 자동 실행된 작업을 확인하세요. 성공하면 workflow run의 Artifacts에서 `remote-screen-share-debug-apk`를 내려받을 수 있습니다.

## 요구사항
- Android 10 이상 권장
- Android 14 이상에서는 화면 캡처 세션을 foreground service로 유지합니다.
- 화면 공유는 Android 시스템 권한창에서 매번 사용자가 승인해야 합니다.

## 보안 원칙
세션은 사용자가 직접 시작하고 중지합니다. 백그라운드 몰래 캡처, 권한 우회, 숨김 실행 기능은 제공하지 않습니다.
