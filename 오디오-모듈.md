# ASAudioPlayer

```swift
class ASAudioPlayer {
	let audioPlayer: AVAudioPlayer?
	let synthesizer: AVSpeechSynthesizer?
}
```

- 함수
    
    ### 재생
    
    ```swift
    enum PlayType {
    	case allPlay
    	case play(let time)
    }
    
    func startPlaying(data: Data, option: PlayType) {}
    ```
    
    ### 정지
    
    ```swift
    func stopPlaying() {}
    ```
    
    ### TTS
    
    ```swift
    func startTTSPlaying(lyrics: String) {}
    ```
    

# ASAudioEditor

- 함수
    
    ### 오디오 합성
    
    ```swift
    func synthesizingAudio(records: [Data]) -> Data {}
    ```
    
    ### 오디오 변조
    
    ```swift
    func modulatingAudio(record: Data) -> Data {}
    ```
    

# ASAudioRecorder

```swift
class ASAudioRecorder {
	let recorder: AVAudioRecorder?
}
```

- 함수
    
    ### 녹음 시작
    
    ```swift
    func startRecording() {}
    
    or 
    
    func startRecording(url: URL) {}
    (녹음을 담당하는 recorder 객체에 녹음 파일이 어디 저장될 지를 지정할 수 있음)
    ```
    
    ### 녹음 종료(n초) n초 후 종료라는 기능은 다른 곳에서 해야 할 것 같음.
    
    ```swift
    func stopRecording() -> Data {}
    ```