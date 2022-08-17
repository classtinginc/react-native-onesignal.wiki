# Migration 전 확인해야될 사항

1. react-native-onesignal 버전업에 OneSignal-Android-SDK 버전이 변경되지 확인
2. typescript가 전역으로 설치되어있는지 확인, `npm ls -g` 명령어로 확인 가능

# Rebase

react-native-onesignal 레포를 포크떠온 레포이기 때문에 upstream 이라는 이름이로 기존 레포의 주소가 저장되어있습니다.

```sh
git remote -v

origin	https://github.com/classtinginc/react-native-onesignal.git (fetch)
origin	https://github.com/classtinginc/react-native-onesignal.git (push)
upstream	https://github.com/OneSignal/react-native-onesignal.git (fetch)
upstream	https://github.com/OneSignal/react-native-onesignal.git (push)
```

아래 명령어로 upstream에서 브랜치를 rebase 하게되면 root 수준의 build.gradle에서 conflict가 발생하게 될텐데요

aar파일을 직접 사용하도록 변경했기 때문에 발생하는것이고 현재 레포의 변경사항을 그대로 유지하도록 해주시면 됩니다. 관련 [커밋](https://github.com/classtinginc/react-native-onesignal/pull/8/commits)

```sh
git rebase upstream/main
```

# OneSignal-Android-SDK 업데이트

1. OneSignal-Android-SDK [레포](https://github.com/OneSignal/OneSignal-Android-SDK) 클론
2. OneSiganl 대시보드에 App Version이 제대로 표시되도록 파일 수정 
```
// onesignal > src > main > java > com > onesignal > Onesignal.java 
// 1521번째 줄

                                                                        versionName 으로 수정
                                                                                ⇣
deviceInfo.put("game_version", packageManager.getPackageInfo(packageName, 0).versionCode);
```
3. OneSiganl-Android-SDK 폴더 루트에서 다음 명령어를 실행해 aar 파일 생성, `./gradlew onesignal:assembleRelease`, 생성된 aar 파일은 onesignal > build > outputs > aar 폴더에서 찾을 수 있습니다.
4. 생성된 aar 파일을 react-native-onesignal 프로젝트 폴더의 android > libs 폴더 아래로 이동
