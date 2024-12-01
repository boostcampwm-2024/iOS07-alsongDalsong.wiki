# AVFoundation에서 제공하는 오디오 녹음을 지원하는 객체

### 초기화

<img width="700" alt="" src="https://github.com/user-attachments/assets/74ced58e-361a-402d-b823-895945f119cc">


URL을 통해 녹음된 파일이 어디 저장될 지를 지정할 수 있다.

format은 다음에 설명할 settings와 거의 동일한 부분이니 settings의 설명과 함께하겠다.

### Settings

**AVFormatIDKey오디오 데이터의 형식을 지정**

**kAudioFormatLinearPCM**

**kAudioFormatMPEG4AAC**

**kAudioFormatAppleLossless**

**kAudioFormatAppleIMA4**

**kAudioFormatiLBC**

**kAudioFormatULaw**

**AVSampleRateKey오디오 sampling rate(초당 샘플되는 횟수)를 지정**

(1Hz동안 샘플되는 횟수가 늘어날수록 녹음 품질의 정도가 달라짐)

**8 kHz to 192kHz**

**AVNumberOfChannelsKey오디오 데이터의 채널 수를 지정**

(채널이 늘어날수록 소리가 나는 방향을 좌,우, 전방부 좌우, 후방, 중앙, 후방부 좌우 등등을 지원함.)

**1 to 64**

**AVEncoderAudioQualityKey오디오의 퀄리티 정도를 지정**

**AVAudioQuality.min**

**AVAudioQuality.low**

**AVAudioQuality.medium**

**AVAudioQuality.high**

**AVAudioQuality.max**

ex) 녹음 시작

```swift
 func startRecording(url: URL) {
        let settings = [
            AVFormatIDKey : Int(kAudioFormatMPEG4AAC),
            AVSampleRateKey : 12000,
            AVNumberOfChannelsKey : 1,
            AVEncoderAudioQualityKey : AVAudioQuality.high.rawValue
        ]
        
        do {
            audioRecorder = try AVAudioRecorder(url: url, settings: settings)
            audioRecorder?.record()
        } catch {
            //
        }
    }
```

사용법은 간단하다.

url을 통해 어디 저장될 지를 지정하고, 원하는 옵션을 넣어 `AVAudioRecorder` 객체를 생성한다.

그리고 `record()` 메서드를 사용하여 녹음을 시작한다.

ex) 녹음 종료

```swift
func stopRecording() {
        audioRecorder?.stop()
    }
```

녹음 종료 또한 간단하게 `stop()`메서드를 통해 종료할 수 있다.

이외에도

`deleteRecording()` 메서드를 통해 `AVAudioRecorder` 객체와 연결된 url의 파일을 삭제가 가능하다.