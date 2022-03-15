# APP VERSION

- OneSignal 대쉬보드에서 보여지는 APP VERSION 의 경우 플랫폼 별로 아래의 값이 사용되어야 합니다.

![image](https://user-images.githubusercontent.com/26512984/158357303-d79a0630-eb51-467b-bf3f-b47afb4019ac.png)


- Android: versionName (package.json 의 version)
- iOS: CFBundleShortVersionString

## 주의

> 네이티브 SDK 버전 업데이트가 필요한 경우 올바른 APP VERSION 이 세팅되는지 필히 체크해야 합니다.

- Native SDK
  - https://github.com/OneSignal/OneSignal-Android-SDK
  - https://github.com/OneSignal/OneSignal-iOS-SDK- 
- 기기 정보 `game_version` 에 적절한 값이 세팅되는지 확인
- (안드로이드 예시) 아래와 같이 구현되어있는데, versionName 을 참조하도록 변경 후 `.aar` 빌드 & RN 프로젝트에 추가
  - `react-native-onesignal` 에서 필요로 하는 SDK 버전 checkout > 코드 수정 > 빌드

```java
// OneSignal-Android-SDK
// OneSignal.java

try {
  deviceInfo.put("game_version", packageManager.getPackageInfo(packageName, 0).versionCode);
} catch (PackageManager.NameNotFoundException e) {}
```