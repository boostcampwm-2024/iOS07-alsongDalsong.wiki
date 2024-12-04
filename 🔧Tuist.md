> ### 프로젝트 모듈화를 위해 Tuist도입을 고려하고 학습하였으나, xcodeproj 파일을 사용해 협업하는 기회를 갖기 위해 적용하지 않았습니다.

## 개요

> ***Tuist는 Xcode 프로젝트의 복잡한 부분을 추상화하고 프로젝트 생성*** 을 활용하여 팀이 대규모 모듈형 프로젝트를 ***유지 관리*** 하고 ***최적화하는*** 데 도움이 되는 명령줄 도구입니다 .
> 
> 
> 오픈 소스이며 Swift로 작성되었습니다.
> 

### 특징

- swift로 작성된 Xcode 프로젝트를 관리할 수 있는 CLI 기반 툴
- .xcodeproj 파일을 깃허브에 올리지 않으므로 충돌 방지
- **Project.swift**, Workspace.swift, Dependencies.swift, Config.swift .. 등등
**Swift 로 프로젝트 설정 가능**
- **함수, 변수, enum, extension 등 Swift 가 제공하는 기능, 자동 완성, 빌드 등 Xcode 에서 제공하는 기능도 사용**
- 모듈화 가능 (모듈로 의존을 제어하면서 객체간 물리적 접근을 제한 시켜 객체를 오용하는 경우를 방지할 수 있음, 말고도 장점이 많죠잉 ^o^ ) [Kanghoon Blog](https://medium.com/daangn/tuist-%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%B4-%EB%AA%A8%EB%93%88-%EA%B5%AC%EC%A1%B0-%EC%9E%90%EB%8F%99%ED%99%94%ED%95%98%EA%B8%B0-f200992d4bf2)
    - 모듈이란?
        
        앱에서 재사용하기 위한 코드 덩어리 (Library, Framwork, Package)
        

### 설치 (넘어가셔도 됩니다)

- mise를 이용하여 설치 (권장)
https://mise.jdx.dev/getting-started.html
    - CLI 설치 방법
    
    ```bash
    
    curl https://mise.run | sh # Mise 설치
    ~/.local/bin/mise --version # 버전 확인
    mise 2024.x.x 
    ```
    
    - mise 활성화 (bash)
    
    ```bash
    echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc
    ```
    
    - mise 활성화 (zsh)
    
    ```bash
    echo 'eval "$(~/.local/bin/mise activate zsh)"' >> ~/.zshrc
    ```
    
- brew를 이용하여 설치
    
    ```bash
    brew install mise
    ```
    

### 어떻게 쓰는건데? (이론편)

[📚Tuist Tutorial 공식 문서](https://docs.tuist.io/tutorials/tuist-tutorials)

- **첫 프로젝트 생성하기**
    
    ```
    tuist init --platform ios
    ```
    
<img width="769" alt="image" src="https://github.com/user-attachments/assets/5293db49-d948-4ac0-898a-07976c595bf6">

- 잘 만들어졌네요 ^0^
- Project 명, Tuist 폴더에있는것들이 중요 ..! (MyFirstTuist/Resources 와 Sources는 평소에 사용하는
- 흠 .. ContentView가 있는걸 보아하니 SwiftUI가 Default로 생성되네요
    - https://chanhhh.tistory.com/m/232
    - Tuist 4.8.0 이상부터는 Default가 SwiftUI 라고합니다. 간단하게 Info.plist와 SceneDelegate를 변경해주면 된답니다. (생각보다 간단함)
- **프로젝트 관리**
    - Tuist를 처음 생성하면 3가지 파일이 생깁니다.
    - Manifast ?
        - Tuist는 projct와 workspace을 정의하고 생성 프로세스를 구성하는 주요 방법으로 Swift 파일을 기본으로 사용합니다. 이러한 파일은 설명서 전체에서 **매니페스트 파일** 이라고 합니다 .

<img width="300" alt="" src="https://github.com/user-attachments/assets/0e56af48-27ee-462c-b48b-530567fd69a6">

- 아래 명령어로 프로젝트를 설정할 수 있습니다.

```bash
tuist edit
```

- Workspace.swift
  - (자동생성 안됨 직접 만들어야함)
  - Project들을 묶어주는 단위로 생각 
  
  ```swift
        // Workspace.swift
        import ProjectDescription
        
        let workspace = Workspace(
            name: "App-Workspace",
            projects: [
                "./App", // Path to directory containing the Project.swift file
            ]
        )
  ```
        
- Project.swift
        
  > 어떻게 .xcodeproj를 만들건지 ?

  > 프로젝트에 대한 전체적인 정보를 이 파일에서 정의 합니다.
         
  - 첫 화면
```swift
import ProjectDescription

let project = Project(
    name: "MyFirstTuist",
    targets: [
        .target(
            name: "MyFirstTuist",
            destinations: .iOS,
            product: .app,
            bundleId: "io.tuist.MyFirstTuist",
            infoPlist: .extendingDefault(
                with: [
                    "UILaunchScreen": [
                        "UIColorName": "",
                        "UIImageName": "",
                    ],
                ]
            ),
            sources: ["MyFirstTuist/Sources/**"],
            resources: ["MyFirstTuist/Resources/**"],
            dependencies: []
        ),
        .target(
            name: "MyFirstTuistTests",
            destinations: .iOS,
            product: .unitTests,
            bundleId: "io.tuist.MyFirstTuistTests",
            infoPlist: .default,
            sources: ["MyFirstTuist/Tests/**"],
            resources: [],
            dependencies: [.target(name: "MyFirstTuist")]
        ),
    ]
)
```
           
- https://tuist.github.io/tuist/main/documentation/projectdescription/fileheadertemplate/
- Target ?
            
<img width="300" alt="" src="https://github.com/user-attachments/assets/d8d23acd-2fcd-4cec-9dae-75d570e316ae">

- 생성자
            
```swift
            public init(
                name: String, // Target 명
                platform: ProjectDescription.Platform, // iOS, macOS 등등
                product: ProjectDescription.Product, // framework, unittest 등등
                productName: String? = nil, 
                bundleId: String,
                deploymentTarget: ProjectDescription.DeploymentTarget? = nil,
                infoPlist: ProjectDescription.InfoPlist? = .default,
                sources: ProjectDescription.SourceFilesList? = nil,
                resources: ProjectDescription.ResourceFileElements? = nil,
                copyFiles: [ProjectDescription.CopyFilesAction]? = nil, // BuildPhase 설정
                headers: ProjectDescription.Headers? = nil,
                entitlements: ProjectDescription.Path? = nil,
                scripts: [ProjectDescription.TargetScript] = [], // Lint같은거 설정
                dependencies: [ProjectDescription.TargetDependency] = [], // 의존성 설정
                settings: ProjectDescription.Settings? = nil,
                coreDataModels: [ProjectDescription.CoreDataModel] = [],
                environment: [String : String] = [:],
                launchArguments: [ProjectDescription.LaunchArgument] = [],
                additionalFiles: [ProjectDescription.FileElement] = []
            )
```
            
- Config.swift
  - Tuist의 기능을 추가할 수 있는 Plugin 설정
  - Swift Version 설정
  - Xcode Version 설정
- Package.swift : Swift 외부 의존성 설정



- 프로젝트 생성
    
```bash
tuist genreate
```
<img width="900" alt="" src="https://github.com/user-attachments/assets/89354440-dcfb-41e8-a426-6292c4eb426f">
    

### 의존성 주입하기

[출처: Kanghoon](https://okanghoon.medium.com/tuist-%EB%A1%9C-%EC%99%B8%EB%B6%80-%EC%9D%98%EC%A1%B4%EC%84%B1-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0-85609e70133c)

Tuist에서 제공하는 외부 의존성 가져와서 사용하는 법

- native Swift Package Manager
    - package에 .remote와 .local 둘중 설정 가능
    
    ```swift
    import ProjectDescription
    
    let project = Project(
        name: "MyFirstTuist",
        packages: [
            .remote(
                url: "https://github.com/ReactiveX/RxSwift.git",
                requirement: .upToNextMajor(from: "6.5.0")
            )
        ],
        targets: [
            .target(
                ...
                dependencies: [
                    .package(product: "RxSwift"),
                ]
            )
        ]
    )
    
    ```
    
- tuist Swift Package Manager
    - Package를 Resolve하고 Framework로 구성해서 사용하는 방법
    - Package.swift 에서 등록 후 사용가능
    
    ```swift
    // Package.swift
    // swift-tools-version: 6.0
    @preconcurrency import PackageDescription
    
    #if TUIST
        import struct ProjectDescription.PackageSettings
    
        let packageSettings = PackageSettings(
            // Customize the product types for specific package product
            // Default is .staticFramework
             productTypes: ["Alamofire": .framework,]
    //        productTypes: [:]
        )
    #endif
    
    let package = Package(
        name: "MyFirstTuist",
        dependencies: [
            // Add your own dependencies here:
             .package(url: "https://github.com/Alamofire/Alamofire", from: "5.0.0"),
            // You can read more about dependencies here: https://docs.tuist.io/documentation/tuist/dependencies
        ]
    )
    
    ```
    
    ```swift
    // Project.swift
    import ProjectDescription
    
    let project = Project(
        name: "MyFirstTuist",
        targets: [
            .target(
                ...
                dependencies: [
                    .external(name: "Alamofire", condition: nil)
                ]
            )
        ]
    )
    
    ```
    
- Tuist Carthage ( 사용할 것 같지 않아서 조사 X )
- Framework(xcframework) ( 흠 ? )

### 추가로 공부해야할 내용들

- Micro Feature Archtecture
    
    https://sunrinnote.tistory.com/182
    
- Library ↔ Framework 차이점
- Static ↔ Dynamic  차이점

---

## 참조 링크

https://github.com/tuist/tuist

> 슴슴한 내용들
> 

https://docs.tuist.io/en/guides/quick-start/install-tuist

https://docs.tuist.io/tutorials/tuist-tutorials

> 딥딥한 내용들
> 

[https://medium.com/daangn/xcodegen-에서-tuist-로-전환하기-3f0156e0c2ea](https://medium.com/daangn/xcodegen-%EC%97%90%EC%84%9C-tuist-%EB%A1%9C-%EC%A0%84%ED%99%98%ED%95%98%EA%B8%B0-3f0156e0c2ea)

https://cau-meng2.tistory.com/140

https://www.youtube.com/watch?v=Up0wYoyY3o0

> 혹시 모를 버그 대비
> 

https://sunrinnote.tistory.com/187