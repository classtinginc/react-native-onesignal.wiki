## Migration 전 확인해야될 사항

1. react-native-onesignal 버전업에 OneSignal-Android-SDK 버전이 변경되지 확인
2. typescript가 전역으로 설치되어있는지 확인, `npm ls -g` 명령어로 확인 가능

## Rebase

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

## OneSignal-Android-SDK 업데이트 (Optional)

> 업데이트 할 react-native-onesignal 버전에서 OneSignal-Android-SDK 버전이 변경되었을 때만 진행 
> 다음 링크에서 브랜치를 변경해가며 확인 가능
> [링크](https://github.com/OneSignal/react-native-onesignal/blob/1cf9c9d402a0b5aadc062829610a9804c84fcdf5/android/build.gradle#L32)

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

## 배포

1. base 브랜치로 classting 브랜치를 지정한 변경사항 PR 생성
2. 머지된 이후 classting 브랜치에서 `package.json` 파일의 `version`을 변경, ex) 4.4.0-ct.1, 4.3.6-ct.6
3. 다음 명령어를 실행하여 배포 스크립트 실행 , ex) `yarn release 4.4.0-ct.1`, 명령어의 args로 배포할 버전을 입력
4. github에 branch, tag가 제대로 생성되었는지 확인
5. 생성된 branch 및 tag에서 dist 폴더가 표시되는지 확인
6. classting-rn 레포 package.json에 기입된 react-native-onesignal의 버전 내용 변경 및 의존성 재설치

## TroubleShooting

### dist 폴더가 없을 때
origin 레포 gitignore에 dist 폴더가 포함되어 있습니다. origin 레포의 package.json을 보면 prepare 명령어가 있는데 이는 npm에 배포된 패키지를 설치할 때 실행되고 prepare는 dist 폴더를 생성하는 역할을 합니다.

npm에 배포하지 않고 사용하기 떄문에 release 스크립트 내용에 dist 폴더를 gitignore에서 제거하는 작업을 추가하였는데요 위 과정을 거치고도 dist 폴더가 없다면 release 스크립트 실행 도중 문제가 발생했다고 보시고 확인하시면 됩니다. 

typescript가 전역적으로 설치되어있지 않다면 다음 명령어를 실행한 이후 release 명령어를 다시 실행해주세요

```sh
npm install typescript -g
```