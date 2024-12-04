> 선행자료: [📒 재생/정지 버튼의 상호배타성](https://github.com/boostcampwm-2024/iOS07-alsongDalsong/wiki/AudioHelper-%EC%A0%9C%EC%9E%91%EA%B8%B0#%EC%9E%AC%EC%83%9D%EC%A0%95%EC%A7%80-%EB%B2%84%ED%8A%BC%EC%9D%98-%EC%83%81%ED%98%B8%EB%B0%B0%ED%83%80%EC%84%B1)
<p align="center">
<image width="300" src="https://github.com/user-attachments/assets/95accf34-3672-4585-83e6-5ef980e47eae">
</p>

위와 같이 앱에서 음악 플레이어를 표시하는 방식은 두 가지가 있습니다.

1. **Large 타입의 MusicPanel**
    - 화면 상단에 위치하며 문제로 출제된 노래를 보여주고 재생합니다.
2. **Compact 타입의 MusicPanel**
    - 화면 하단에 위치하며 사용자가 정답이라고 생각하는 노래를 표시하고 재생합니다.

이 두 컴포넌트는 **표시하는 내용과 동작은 동일**하지만, **크기와 레이아웃**만 다릅니다. 따라서 동일한 동작을 처리하기 위해 **MusicPanelType**이라는 열거형으로 컴포넌트의 스타일을 정의했습니다.

```swift
enum MusicPanelType {
    case large, compact
}
```

---

## **문제점과 해결 방법**
<p align="center">
<image width="250" src="https://github.com/user-attachments/assets/b7d1ba0f-77fc-4ee9-9896-fded4eec3a17">
</p>

### **문제점**

MusicPanel은 `AudioHelper`의 `ButtonState`를 옵저빙하여 버튼 상태를 변경합니다.

이전 구조에서는 파일 소스의 상태를 단순히 두 가지로 나눴습니다:

- `record` (로컬 녹음 파일)
- `imported` (네트워크에서 다운로드한 파일)

이 방식은 한 화면에 두 개의 imported 타입의 MusicPanel이 있을 때 적합하지 않았습니다.

두 개의 버튼이 서로 동일한 상태로 동작해버리는 문제가 발생했기 때문입니다.

### **해결 방법**

`FileSource`를 세분화하여 **MusicPanelType**에 따라 구분하도록 변경했습니다.

```swift
enum FileSource: Equatable {
    case imported(MusicPanelType)
    case recorded
}
```

이제 `FileSource`가 `imported`인 경우에도 `.compact` 또는 `.large`를 명시할 수 있게 되었습니다.

이 방법은 확장성에는 약간의 한계가 있지만, 현재 기획 요구사항에는 충분히 부합합니다.

---

## **로직 설명**

### **AudioHelper와 MusicPanel의 상호작용**

- `AudioHelper`는 재생 중인 파일의 상태를 `playerStatePublisher`를 통해 알립니다.
- MusicPanel의 ViewModel은 이를 구독하여 버튼 상태를 업데이트합니다.
- 각 MusicPanel은 자신의 `type`(`compact` 또는 `large`)에 해당하는 상태만 변경합니다.

### **구독 및 상태 변경**

`bindAudioHelper` 메서드는 `AudioHelper.shared.playerStatePublisher`를 구독하여 상태 변화가 있을 때 `updateButtonState`를 호출합니다.

1. **파일 소스가 `.imported`일 경우**:
    - 소스의 `panelType`(`compact` 또는 `large`)에 따라 버튼 상태를 변경합니다.
    - 재생 중이면 `.playing`, 그렇지 않으면 `.idle` 상태로 업데이트됩니다.
2. **그 외 경우 (`recorded` 등)**:
    - 모든 버튼 상태를 `.idle`로 초기화합니다.

```swift
private func bindAudioHelper() {
    Task {
        await AudioHelper.shared.playerStatePublisher
            .receive(on: DispatchQueue.main)
            .sink { [weak self] source, isPlaying in
                switch source {
                case let .imported(panelType):
                    self?.updateButtonState(type: panelType, isPlaying ? .playing : .idle)
                default:
                    if isPlaying {
                        self?.updateButtonState(type: .compact, .idle)
                        self?.updateButtonState(type: .large, .idle)
                    }
                }
            }
            .store(in: &cancellables)
    }
}
```

---

## **핵심 코드**

### **버튼 상태 업데이트**

MusicPanel은 자신의 `type`과 일치하는 경우에만 버튼 상태를 업데이트합니다.

```swift
private func updateButtonState(type: MusicPanelType, _ state: AudioButtonState) {
    if self.type == type {
        buttonState = state
    }
}
```

---

## **제약과 개선사항(리팩토링 예정)**

### **1. 확장성 부족**

`FileSource`의 케이스인 `imported(MusicPanelType)`와 `recorded`라는 구조는 현재 기획 요구사항에는 적합하지만, 새로운 파일 소스나 추가 MusicPanel 타입이 생길 경우 유연한 대처가 어렵습니다.

- 예를 들어, 다른 크기나 역할을 가진 새로운 `MusicPanelType`이 추가되면 기존 코드의 여러 부분을 수정해야 합니다.
- `FileSource`에 케이스를 계속 추가해야 하며, 이는 코드 복잡도를 증가시킵니다.
    
    ### **개선 방향**
    
    - **열거형 대신 프로토콜 채택**
        
        `FileSource`를 열거형 대신 프로토콜로 바꾸고, 각 파일 소스를 별도의 타입으로 구현합니다.
        
        - 프로토콜로 공통 인터페이스를 정의하고, 개별 소스가 이를 준수하도록 함으로써 확장성을 높입니다.
        
        **예시**:
        
        ```swift
        protocol FileSource {
            var identifier: String { get }
            var sourceType: String { get }
        }
        
        struct ImportedSource: FileSource {
            let panelType: MusicPanelType
            var identifier: String { "Imported-\(panelType)" }
            var sourceType: String { "imported" }
        }
        
        struct RecordedSource: FileSource {
            var identifier: String { "Recorded" }
            var sourceType: String { "recorded" }
        }
        ```
        
        - 새로운 소스를 추가할 경우 단순히 새로운 타입을 추가합니다.
        - 기존 코드를 수정하지 않고도 새로운 소스 지원이 가능해집니다.
    - **결합도를 줄인 상태 업데이트 로직**
        - `switch case`를 사용하지 않고, 소스별 동작을 소스 자체에 포함시킵니다.
        - `FileSource`를 통해 상태 관리와 UI 업데이트가 가능해집니다.

### **2. 명시적 타입 검사**

`FileSource`의 `.imported(MusicPanelType)`를 사용하면, 각 패널의 상태를 구분할 때 타입 검사가 반복적으로 발생합니다.

### **개선 방향**

- **타입별 책임 분리**
    - `FileSource`가 자신이 속한 패널 타입을 반환하거나, 이를 직접 처리하도록 책임을 분리합니다.
    - 명시적으로 타입을 검사하지 않고 다형성을 활용하여 동작을 정의합니다.
    
    **예시**:
    
    ```swift
    protocol FileSource {
        func updateButtonState(isPlaying: Bool) -> AudioButtonState
    }
    
    struct ImportedSource: FileSource {
        let panelType: MusicPanelType
    
        func updateButtonState(isPlaying: Bool) -> AudioButtonState {
            isPlaying ? .playing : .idle
        }
    }
    
    struct RecordedSource: FileSource {
        func updateButtonState(isPlaying: Bool) -> AudioButtonState {
            isPlaying ? .recording : .idle
        }
    }
    
    ```
    
- **ViewModel의 상태 업데이트 단순화**
    - `FileSource`에서 상태를 직접 관리하므로, ViewModel은 `FileSource`의 메서드를 호출하기만 하면 됩니다.
    
    **변경된 상태 업데이트 로직**:
    
    ```swift
    func bindAudioHelper() {
        Task {
            await AudioHelper.shared.playerStatePublisher
                .receive(on: DispatchQueue.main)
                .sink { [weak self] source, isPlaying in
                    self?.buttonState = source.updateButtonState(isPlaying: isPlaying)
                }
                .store(in: &cancellables)
        }
    }
    
    ```