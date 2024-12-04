## 오디오 모듈

기본적으로 오디오를 재생하고 녹음하는 기능이 필요하였기 때문에 오디오 관련 기능을 담당하는 모듈인 [ASAudioKit](https://github.com/boostcampwm-2024/iOS07-alsongDalsong/wiki/ASAudioKit)을 제작하였습니다.

해당 모듈은 다음과 같은 기능을 가지고 있습니다.

```swift
// ASAudioKit
ASAudioPlayer: 오디오 재생(전체, 일부) 및 정지, 재생 여부, 현재 타임라인, 오디오 파일 길이, 현재 재생하고 있는 데시벨, 정지 후 실행되는 클로저
ASAudioRecorder: 오디오 녹음 시작 및 정지, 녹음 여부, 녹음파일 길이, 현재 입력되는 데시벨
```

## AudioHelper

저희 앱은 기본적으로 동시에 두 개 이상의 오디오 작업을 제한합니다. 즉 한 화면에 두 개 이상의 오디오 작업은 상호배타적입니다.

따라서 단 하나의 Player와 Recorder를 유지해야 하기에 이것을 관리하는 객체인 AudioHelper를 구현했습니다.

AudioHelper는 싱글톤 actor로 제작되었으며 player와 recorder를 하나씩 가지고 있습니다.

```swift
actor AudioHelper {
    static let shared = AudioHelper()
    private var recorder: ASAudioRecorder?
    private var player: ASAudioPlayer?
}
```

### AudioHelper가 actor인 이유

`AudioHelper`가 `actor`로 구현된 이유는 **데이터의 안전한 동시성 관리**와 **상태 보호**를 위해서입니다. 이를 통해 동시에 여러 작업이 수행될 때 발생할 수 있는 데이터 충돌 문제를 방지하고, 비동기 환경에서 데이터 일관성을 보장할 수 있습니다. 다음과 같은 이유들이 있습니다.

---

### 1. **동시성 문제 방지**

`AudioHelper` 내부에는 `ASAudioRecorder`, `ASAudioPlayer`와 더불어 상태를 관리하는 다양한 프로퍼티(`source`, `playType`, `isConcurrent`)가 있습니다. 이 프로퍼티들이 동시에 여러 Task에 의해 읽히거나 쓰일 가능성이 있습니다.

- 예를 들어, 녹음 중에 다른 Task가 `stopRecording()`을 호출하면 `recorder`의 상태가 변경될 수 있습니다.
- `player`와 `recorder`는 각각 독립적으로 실행되는 객체이므로 동시성 관리가 필요합니다.

`actor`는 내부의 데이터에 대한 **단일 진입점**을 보장하기 때문에 한 번에 하나의 Task만 `AudioHelper`의 상태에 접근할 수 있습니다. 따라서 동시 접근을 막을 수 있습니다.

---

### 2. **비동기 작업에서 상태 보호**

`AudioHelper`의 메서드는 비동기로 동작하며, 녹음, 재생, 시각화 등의 작업을 수행합니다. 이런 비동기 작업은 중첩 호출될 가능성이 있으며, 데이터 손상이 일어날 수 있습니다.

- 예를 들어, `startPlaying()` 호출 중에 다른 Task가 `stopPlaying()`을 호출하면 `player` 상태가 예상치 못하게 변경될 수 있습니다.
- `isRecording()`이나 `isPlaying()`과 같은 상태 확인 메서드도 동시에 호출되면 정확한 상태를 반환하지 못할 가능성이 있습니다.

`actor`는 비동기 작업이 병렬로 실행되더라도, 상태를 변경하거나 읽는 작업이 **순차적으로 실행**되도록 보장합니다.

---

### 3. **Combine과의 통합**

`AudioHelper`는 `PassthroughSubject`를 통해 Combine의 **Pub-Sub 패턴**을 활용합니다. 이러한 퍼블리셔는 주로 이벤트 기반으로 상태를 전달하는데, 동시성 문제를 잘못 처리하면 구독자에게 잘못된 상태가 전달될 수 있습니다.

- 예를 들어, `amplitudeSubject`와 관련된 진폭 계산 작업(`calculateAmplitude()`)이 여러 Task에서 동시에 실행되면, 구독자에게 불완전하거나 모순된 데이터가 전달될 수 있습니다.

`actor`로 선언함으로써, Combine 퍼블리셔가 안전한 방식으로 상태 변경을 감지하고 데이터를 발행할 수 있습니다.

---

### 4. **캡슐화된 데이터 보호**

`AudioHelper`의 프로퍼티(예: `recorder`, `player`)는 외부에서 직접 접근할 수 없고, 메서드 호출을 통해서만 간접적으로 접근이 가능합니다. 이 접근을 제어하기 위해 `actor`는 내부 데이터를 **직렬화된 액세스**로 보호합니다.

---

### 5. **간결한 동시성 관리**

`actor`를 사용하면 내부적으로 `DispatchQueue`를 관리하거나 동시성을 제어하는 코드를 추가할 필요가 없습니다. `actor`의 동작은 기본적으로 thread-safe하며,  DispatchQueue에 추가하는 코드 없이도 동시성 문제를 방지할 수 있습니다:

---

### 현재 녹음중인 오디오의 파형 만들기
![image](https://github.com/user-attachments/assets/6514e45b-5be0-4ab8-a14b-d796b919a0d4)

현재 녹음 중인 상태를 사용자에게 인지시키기 위해 오디오 파형을 실시간으로 생성해야 했습니다. 위와 같이 애플 기본 음성 메모 앱을 참고한 UI를 구현하였는데, 방법은 다음과 같습니다.

### 1. 파형 갯수 설정

기본적으로 더도 덜도 말고 6초까지만 녹음을 허용합니다. 이때 생길 수 있는 파형 column의 최적 갯수를 계산해 보니, 0.125초마다 샘플링해 총 48개의 column을 만드는 것이 좋겠다는 결론이 도출되었습니다.

### 2. 샘플링

시각화 함수가 실행되면, 0.125초마다 작업을 수행하는 타이머가 실행됩니다. 이 타이머는 진폭을 계산하는 함수인 `calculateRecorderAmplitude`를 호출합니다. 이 함수는 호출되는 시점에 `AVAudioRecorder`에 입력되는 소리의 데시벨을 계산합니다. 이후 계산값은 `amplitudeSubject`를 통해 publish됩니다. 자세한 공식은 Waveform 제작기를 참고하시면 됩니다.

### 3. 시각화

위 컴포넌트의 이름은 `RecordingPanel`입니다. 이 뷰의 뷰모델에서 녹음 함수를 호출하고 `amplitudeSubject`를 구독하여 계산되는 진폭을 받습니다. 계산된 진폭이 receive될 때마다 `RecordingPanel`은 파형을 표시하는 컴포넌트인 `WaveForm`의 파형 업데이트 함수를 호출합니다.

```swift
// RecordingPanel.swift
viewModel.$recorderAmplitude
    .receive(on: DispatchQueue.main)
    .sink { [weak self] amplitude in
		    // 새롭게 계산된 진폭으로 waveFormView를 업데이트하는 함수 호출
        self?.updateWaveForm(amplitude: CGFloat(amplitude))
    }
    .store(in: &cancellables)
    
private func updateWaveForm(amplitude: CGFloat) {
    waveFormView.updateAmplitude(with: amplitude)
}

// WaveForm.swift
// 새롭게 계산된 진폭과 파형을 업데이트할 방향을 받는 함수
func updateAmplitude(with amplitude: CGFloat, direction: Direction = .LTR) {
		// 48개의 column 이상의 계산값은 무시
    guard columns.count == numOfColumns, count < numOfColumns else { return }
    let index = direction == .LTR ? count : numOfColumns - count - 1
    // 업데이트할 column index를 찾고 파형 업데이트
    columns[index].path = computeNewPath(for: columns[index], with: amplitude)
    columns[index].fillColor = circleColor.cgColor
    count += 1
}
```

### 재생/정지 버튼의 상호배타성
<p align="center">
<image width="500" src="https://github.com/user-attachments/assets/dba794e2-9df6-4535-b404-532c2a0ca22f" align="center">
</p>

### **문제 정의**

앱에서 **두 개 이상의 오디오 플레이어**가 존재하며, 동시에 동작하지 않도록 **상호배타적**으로 작동해야 합니다. 예를 들어, 한 플레이어에서 음악이 재생 중일 때 다른 플레이어를 재생하려고 하면, 기존 음악은 정지하고 새로운 플레이어만 활성화되어야 합니다. 또한 재생/정지 버튼 상태가 정확히 반영되어야 합니다.

---

### **구현 방안**

### **1. 플레이어 상태 관리**

`AudioHelper`는 앱에서 단 하나의 플레이어와 레코더를 관리하며, **플레이어의 상태**를 관리하기 위해 **Combine의 퍼블리셔**를 활용합니다.

### **플레이어 구분**

- `FileSource` 열거형으로 각 플레이어를 **구분**합니다.
    - `imported`: 네트워크에서 가져온 오디오 파일
    - `recorded`: 사용자가 녹음한 로컬 오디오 파일

```swift
enum FileSource: Equatable {
    case imported
    case recorded
}
```

### **상태 변화 알림**

- `AudioHelper`는 `PassthroughSubject`를 사용하여 **플레이어의 상태**를 발행합니다.
- 재생 여부와 파일 소스를 **튜플 형태로 방출**합니다.

```swift
// AudioHelper.swift
private let playerStateSubject = PassthroughSubject<(FileSource, Bool), Never>()

var playerStatePublisher: AnyPublisher<(FileSource, Bool), Never> {
    playerStateSubject.eraseToAnyPublisher()
}

func startPlaying(_ file: Data?, sourceType type: FileSource = .imported) {
		...
    // 재생하는 파일 소스 타입 저장
    sourceType = type
    // 현재 재생 중인 상태 발행
    playerStateSubject.send((sourceType, true))
	  ...
}

func stopPlaying() {
		...
    // 현재 재생 중인 상태를 false로 발행
    playerStateSubject.send((sourceType, false))
    ...
}
```

---

### **2. 상태를 구독하여 버튼 업데이트**

- 각각의 **뷰모델**이 `AudioHelper`의 `playerStatePublisher`를 구독하여 재생/정지 상태를 **실시간으로 반영**합니다.

```swift
// RecordingPanelViewModel.swift
private func bindAudioHelper() {
    AudioHelper.shared.playerStatePublisher
        .receive(on: DispatchQueue.main)
        .sink { [weak self] source, isPlaying in
            switch source {
                case .recorded: // 녹음된 파일 재생 상태 변경
                    self?.updateButtonState(isPlaying ? .playing : .idle)
                default:
                    if isPlaying { self?.updateButtonState(.idle) } // 다른 플레이어가 재생을 시작했다면 idle로
            }
        }
        .store(in: &cancellables)
}

```

```swift
// MusicPanelViewModel.swift
private func bindAudioHelper() {
    AudioHelper.shared.playerStatePublisher
        .receive(on: DispatchQueue.main)
        .sink { [weak self] source, isPlaying in
            switch source {
                case .importe
                    self?.updateButtonState(isPlaying ? .playing : .idle)
                default:
                    if isPlaying { self?.updateButtonState(.idle) }
            }
        }
        .store(in: &cancellables)
}

```

---

### **3. 재생/정지 버튼 업데이트**

- 각 뷰모델에서 재생 상태에 따라 버튼 상태를 업데이트하는 함수가 실행됩니다.

```swift
// PanelViewModel.swift
func updateButtonState(_ state: PlayButtonState) {
    self.buttonState = state
}

```

---

### **4. 녹음기와의 상호작용**

- 녹음기와의 관계도 동일한 방식으로 처리합니다. `recorderStatePublisher`를 활용하여 녹음 여부를 발행하고 구독합니다.

```swift
private let recorderStateSubject = PassthroughSubject<Bool, Never>()

var recorderStatePublisher: AnyPublisher<Bool, Never> {
    recorderStateSubject.eraseToAnyPublisher()
}

func startRecording() {
		...
    recorderStateSubject.send(true)
    ...
}

func stopRecording() {
		...
    recorderStateSubject.send(false)
    ...
}

```

- 이를 통해 플레이어가 재생 중일 때 녹음 버튼이 비활성화되도록 설정할 수 있습니다.