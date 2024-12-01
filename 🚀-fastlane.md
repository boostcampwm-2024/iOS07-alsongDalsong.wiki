## fastlane 이란?

테스트 및 배포까지의 일련의 과정을 자동화하여 불필요한 작업 시간을 단축해주는 자동화 툴

## 제공되는 기능

- **스크린샷 자동화**
    - 국가별 언어로 번역된 앱 모습을  자동으로 캡쳐 및 앱스토어에 등록
- **베타 배포 자동화**
    - ex) iOS의 배포하기 전 테스트 앱을 올리는 TestFlight에 자동으로 올라가게끔 만들기
- **앱 배포 자동화(심사까지**)
- **자동화된 코드 서명**
    - ex) 서명 인증서를 팀 간에 공유하고 동일한 프로젝트에서 같은 인증서로 관리될 수 있게 함.(무려 갱신까지 해줌)

## 설치 방법

- **Fastlane을 위한 Xcode 커맨드라인 툴을 설치**
    
    `xcode-select --install`
    
- **fastlane을 설치**
    
    `brew install fastlane`
    

## 프로젝트 별 fastlane 설정하기

코코아팟을 프로젝트에 적용하는 것과 동일하게 fastlane도 동일

프로젝트 위치에서  아래 명령어 입력

`fastlane init`


![](https://file.notion.so/f/f/a498922c-6656-4da5-aeeb-25ad11d55a56/dee4577c-474f-4fad-b354-56078ed2349d/image.png?table=block&id=12de7c2f-d62b-8051-a1de-c8ca9b82d6b0&spaceId=a498922c-6656-4da5-aeeb-25ad11d55a56&expirationTimestamp=1733169600000&signature=lbfqa-2tnPDzwPyi-idIuRpGQyBnSK-suS8AayCZcgk&downloadName=image.png)  
[출처](https://danawalab.github.io/common/2022/08/23/Fastlane.html)

1. 자동화된 스크린샷 옵션
2. 자동화된 TestFlight에 베타 앱 배포
3. 자동화된 앱 배포
4. 사용자 임의 옵션

1, 2, 3의 경우 위에 설명한 가장 일반적인 자동화 옵션을 제공하고 4번을 통해 사용자가 원하는 자동화를 구현할 수 있다.

옵션을 선택하고 나서 앱의 ID, 개발자 정보를 입력하게 되면 fastlane 폴더가 생성된다.

해당 폴더 내부에는 Appfile, Fastfile, Matchfile, Pluginfile이 들어있다.

- **파일 별 설명**
    - Appfile은 앱의 ID, (iOS의 경우 apple id, team id 등) 배포시 필요한 환경에 대한 정보를 보관하는 파일로 fastlane은 매번 실행될때마다 Appfile에 기입된 내용을 보고 환경을 세팅하게 됩니다.
    - Fastfile은 fastlane을 통해 어떤 작업을 할지 ‘lane’을 정의하는 파일이고 각 lane은 해당 lane이 어떤 ‘action’ 을 할지 정의하는 것으로 구성되어 있습니다.
    - Matchfile은 원격 저장소에서 모든 인증서를 관리하려고자 할때 인증서의 종류와 원격저장소의 주소등을 입력하는 파일입니다. Fastlane의 [[match](https://docs.fastlane.tools/actions/match/)](https://docs.fastlane.tools/actions/match/) 기능을 사용하는 경우 생성됩니다.
    - Pluginfile은 fastlane의 모든 플러그인을 관리하는 파일입니다.
    - 쏙 앱의 경우 ios_build_and_upload 라는 lane에 build_app() 과 firebase_app_distribution() 이라는 fastlane이 제공하는 action을 사용하여 iOS 앱을 빌드하고 firebase에 배포하도록 설정하였습니다.
    - (출처: https://danawalab.github.io/common/2022/08/23/Fastlane.html)

fastlane에서 제공하는 [action](https://docs.fastlane.tools/actions/)들

일단 배포는 무시하고 apple Login과 같은 기능을 제공하는 계정의 같은 프로파일로 팀이 공유해야하므로 code Signing을 공유하는 Match를 사용하는 방법에 대해 설명하겠다! (MusicKit도 여기 포함되려나?)

## Match와 cert and sigh 방식

cert and sigh 방식이란, 로컬에 저장된 인증서와 개인 키가 있는 지 확인 후, 인증서와 프로파일을 다운받아주는 방식

Match 방식이란, 원격에 저장된 인증서와 개인 키를 확인 해 해당 기기에 인증서와 프로파일을 다운받아 주는 방식

우리는 동일한 프로젝트에서 작업해야하기에 각각의 로컬에 가지고 있기에는 번거로움으로 Match 방식에 대해 알아보자.

# match 방식 적용하기

https://ios-development.tistory.com/1164

이 부분에 대해서는 위의 사이트를 제가 복붙할 것만 같아 링크로 남겨놓았습니다…

추후에 정리해서 작성하겠습니다.

- 삽질 관련 https://ho8487.tistory.com/m/149

## 참조 링크

[[[CI/CD] fastlane + Github Actions을 이용한 iOS 배포 자동화 구축](https://medium.com/@kyuchul2/ci-cd-fastlane-github-actions%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-ios-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94-%EA%B5%AC%EC%B6%95-6c777a63aa13)](https://medium.com/@kyuchul2/ci-cd-fastlane-github-actions%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-ios-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94-%EA%B5%AC%EC%B6%95-6c777a63aa13)

[[iOS) Code Signing 과 Fastlane match 설정](https://gyuios.tistory.com/272#google_vignette)](https://gyuios.tistory.com/272#google_vignette)

[[[Fastlane] Fastlane Match 도입해보기 (계속된 삽질)](https://ho8487.tistory.com/m/149)](https://ho8487.tistory.com/m/149)

[[[fastlane] fastlane 환경변수 사용 방법 (.env.default 사용하여 가장 간단한 match 사용방법, Certificate 갱신 방법)](https://ios-development.tistory.com/1164)](https://ios-development.tistory.com/1164)

[[Getting Started - fastlane docs](https://docs.fastlane.tools/codesigning/getting-started/)](https://docs.fastlane.tools/codesigning/getting-started/)

[[fastlane - App automation done right](https://fastlane.tools/)](https://fastlane.tools/)

[[Fastlane을 이용한 앱 자동 배포](https://danawalab.github.io/common/2022/08/23/Fastlane.html)](https://danawalab.github.io/common/2022/08/23/Fastlane.html)