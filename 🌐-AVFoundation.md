[[AVFoundation | Apple Developer Documentation](https://developer.apple.com/documentation/avfoundation)](https://developer.apple.com/documentation/avfoundation)

요약

비디오, 오디오에 대한 거의 모든 작업을 할 수 있습니다.

비디오: 비디오 트랙 합성, 오디오 트랙 추출, 썸네일 또는 각 시점의 이미지 추출, 포맷, 화질 및 크기 변경, 비트레이트와 프레임 변경, 비디오 효과(필터), 실시간 재생(HLS)

오디오: 오디오 트랙 합성, 샘플레이트 변경, 특수효과 추가(리버브, 딜레이, 디스토션), TTS, 포맷 변경

# **AVFoundation**

**Work with audiovisual assets, control device cameras, process audio, and configure system audio interactions.**

오디오 및 비디오 자산을 다루고, 기기 카메라를 제어하며, 오디오를 처리하고, 시스템 오디오 상호작용을 구성합니다.

## [**[Overview](https://developer.apple.com/documentation/avfoundation#overview)**](https://developer.apple.com/documentation/avfoundation#overview)

AVFoundation combines several major technology areas that together encompass a wide range of tasks for inspecting, playing, capturing, and processing audiovisual media on Apple platforms.

AVFoundation은 Apple 플랫폼에서 오디오비주얼 미디어를 검사, 재생, 캡처 및 처리하기 위한 광범위한 작업을 포괄하는 여러 주요 기술 영역을 결합한 프레임워크입니다.

## [**[Topics](https://developer.apple.com/documentation/avfoundation#topics)**](https://developer.apple.com/documentation/avfoundation#topics)

### [**[Essentials](https://developer.apple.com/documentation/avfoundation#4452828)**](https://developer.apple.com/documentation/avfoundation#4452828)

[[AVFoundation updates](https://developer.apple.com/documentation/updates/avfoundation)](https://developer.apple.com/documentation/updates/avfoundation)

Learn about important changes to AVFoundation.

AVFoundation의 중요한 변경 사항에 대해 알아봅니다.

---

### [**[Common](https://developer.apple.com/documentation/avfoundation#3643888)**](https://developer.apple.com/documentation/avfoundation#3643888)

[[Media assets 미디어 에셋](https://www.notion.so/Media-assets-12de7c2fd62b80ce93f5e847f4b7ae21?pvs=21)](https://www.notion.so/Media-assets-12de7c2fd62b80ce93f5e847f4b7ae21?pvs=21)

Load media assets from files and streams to inspect their attributes, tracks, and embedded metadata.

파일 및 스트림에서 미디어 에셋을 로드하여 속성, 트랙 및 포함된 메타데이터를 검사합니다.

[Media reading and writing 미디어 읽기 및 쓰기](https://www.notion.so/Media-reading-and-writing-12de7c2fd62b80b18b56fc8244b48693?pvs=21)

Read images from video, export to alternative formats, and perform sample-level reading and writing of media data.

비디오에서 이미지를 읽고, 다른 형식으로 내보내고, 미디어 데이터의 샘플 수준 읽기 및 쓰기를 수행할 수 있습니다.

[[Media types and utilities 미디어 타입 및 유틸리티](https://www.notion.so/Media-types-and-utilities-12de7c2fd62b806c88b1fb0922bb06b2?pvs=21)](https://www.notion.so/Media-types-and-utilities-12de7c2fd62b806c88b1fb0922bb06b2?pvs=21)

Identify the types of content and file formats that AVFoundation supports.

AVFoundation이 지원하는 콘텐츠 및 파일 형식을 식별합니다.

[Video settings 동영상 설정](https://www.notion.so/Video-settings-12de7c2fd62b80d3b882c514bd2b66df?pvs=21)

Configure video processing settings using standard key and value constants.

표준 키 및 값 상수를 사용하여 비디오 처리 설정을 구성합니다.

[Audio settings 오디오 설정](https://www.notion.so/Audio-settings-12de7c2fd62b80999180c0e0fe16c524?pvs=21)

Configure audio processing settings using standard key and value constants.

표준 키 및 값 상수를 사용하여 오디오 처리 설정을 구성합니다.

---

### [**[Playback 재생](https://developer.apple.com/documentation/avfoundation#2863976)**](https://developer.apple.com/documentation/avfoundation#2863976)

[[Media playback 미디어 재생](https://www.notion.so/Media-playback-12de7c2fd62b807a9b78c1316a4ae9a2?pvs=21)](https://www.notion.so/Media-playback-12de7c2fd62b807a9b78c1316a4ae9a2?pvs=21)

Manage the playback of media assets and interstitial content, independent of how you present that content in your interface.

미디어 에셋과 중간 삽입 콘텐츠(중간 광고 등)의 재생을 관리하며, 해당 콘텐츠를 인터페이스에서 어떻게 표시하든지 관계없이 재생을 제어할 수 있습니다.

[[Offline playback and storage 오프라인 재생 및 저장](https://www.notion.so/Offline-playback-and-storage-12de7c2fd62b80f9a8d0e048e8584a57?pvs=21)](https://www.notion.so/Offline-playback-and-storage-12de7c2fd62b80f9a8d0e048e8584a57?pvs=21)

Download streamed content to disk to allow offline playback, and define policies to automatically remove downloaded assets.

스트리밍된 콘텐츠를 디스크에 다운로드하여 오프라인 재생을 허용하고, 다운로드한 자산을 자동으로 제거하도록 정책을 정의합니다.

[[Streaming and AirPlay 스트리밍 및 AirPlay](https://developer.apple.com/documentation/avfoundation/streaming_and_airplay)](https://developer.apple.com/documentation/avfoundation/streaming_and_airplay)

Stream content wirelessly to other devices using AirPlay, and handle requests involving FairPlay-protected assets.

AirPlay를 사용하여 다른 장치로 콘텐츠를 무선으로 스트리밍하고, FairPlay로 보호되는 에셋과 관련된 요청을 처리할 수 있습니다.

[[Sample buffer playback 샘플 버퍼 재생](https://developer.apple.com/documentation/avfoundation/sample_buffer_playback)](https://developer.apple.com/documentation/avfoundation/sample_buffer_playback)

Create custom controllers to play and synchronize the timing of sample buffer streams.

커스텀 컨트롤러를 만들어 샘플 버퍼 스트림의 타이밍을 재생하고 동기화합니다.

---

### [**Capture** 캡처](https://developer.apple.com/documentation/avfoundation#2863981)

[[Capture setup 캡처 설정](https://www.notion.so/Capture-setup-12de7c2fd62b8006baa5db1d0fae9ee4?pvs=21)](https://www.notion.so/Capture-setup-12de7c2fd62b8006baa5db1d0fae9ee4?pvs=21)

Configure built-in cameras and microphones, and external capture devices, for media capture.

미디어 캡처를 위해 내장 카메라와 마이크, 외부 캡처 장치를 구성합니다.

[Photo capture 사진 캡처](https://developer.apple.com/documentation/avfoundation/photo_capture)

Capture high-quality still images, Live Photos, and supporting photo data.

고품질 스틸 이미지, Live Photo 및 지원하는 사진 데이터를 캡처합니다.

[Audio and video capture 오디오 및 비디오 캡처](https://www.notion.so/Audio-and-video-capture-12de7c2fd62b806fbf68e3de363c5e09?pvs=21)

Capture audio and video directly to media files, or capture streams of media for direct access to media sample buffers.

오디오 및 비디오를 미디어 파일로 직접 캡처하거나 미디어 샘플 버퍼에 직접 액세스할 수 있도록 미디어 스트림을 캡처할 수 있습니다.

[Additional data capture 추가 데이터 캡처](https://developer.apple.com/documentation/avfoundation/additional_data_capture)

Capture additional data including depth and metadata, and synchronize capture from multiple outputs.

깊이 및 메타데이터를 포함한 추가 데이터를 캡처하고 여러 출력에서 캡처를 동기화합니다.

---

### [**Editing 편집**](https://developer.apple.com/documentation/avfoundation#3643894)

[Composite assets 복합 에셋](https://www.notion.so/Composite-assets-12de7c2fd62b80e89aa3d17de913d380?pvs=21) 

Combine tracks and segments of tracks from multiple assets into a composite asset that you can play or process.

여러 자산의 트랙과 트랙 세그먼트를 재생하거나 처리할 수 있는 복합 자산으로 결합합니다.

[QuickTime movies 퀵 타임 무비](https://developer.apple.com/documentation/avfoundation/quicktime_movies) 

Access the contents of a QuickTime movie file, and perform sample-level edits of its media tracks.

QuickTime 동영상 파일의 내용에 액세스하고 해당 미디어 트랙의 샘플 수준 편집을 수행할 수 있습니다.

[Video effects 비디오 효과](https://developer.apple.com/documentation/avfoundation/video_effects)

Define standard video transition effects, synchronize layer animations with media timing, and create custom video compositors.

표준 비디오 전환 효과를 정의하고, 레이어 애니메이션을 미디어 타이밍과 동기화하고, 사용자 정의 비디오 컴포지터를 만들 수 있습니다.

[Audio mixing 오디오 믹싱](https://www.notion.so/Audio-mixing-12de7c2fd62b808aa2cee451da5350bb?pvs=21)

Define how to mix the audio levels from multiple audio tracks over an asset’s duration.

에셋의 재생시간 동안 여러 오디오 트랙의 오디오 레벨을 믹싱하는 방법을 정의합니다.

---

### [**Audio 오디오**](https://developer.apple.com/documentation/avfoundation#2863977)

[[Audio playback, recording, and processing 오디오 재생, 녹음 및 처리](https://www.notion.so/Audio-playback-recording-and-processing-12de7c2fd62b80029cefc98c310d11f0?pvs=21)](https://www.notion.so/Audio-playback-recording-and-processing-12de7c2fd62b80029cefc98c310d11f0?pvs=21)

Play, record, and process audio; configure your app’s system audio behavior.

오디오를 재생, 녹음 및 처리합니다. 앱의 시스템 오디오 동작을 구성합니다.

[Speech synthesis 음성 합성](https://developer.apple.com/documentation/avfoundation/speech_synthesis)

Configure voices to speak strings of text.

텍스트 문자열을 말하도록 음성을 구성합니다.

---

### [**Errors 오류**](https://developer.apple.com/documentation/avfoundation#2936460)

[`let AVFoundationErrorDomain: String`](https://developer.apple.com/documentation/avfoundation/avfoundationerrordomain)

The error domain of AVFoundation errors.

AVFoundation 오류의 오류 도메인입니다.

[`struct AVError`](https://developer.apple.com/documentation/avfoundation/averror)

A structure that defines the errors that framework operations can generate.

프레임워크 작업이 생성할 수 있는 오류를 정의하는 구조체입니다.

[**[Media assets](https://www.notion.so/Media-assets-12de7c2fd62b80ce93f5e847f4b7ae21?pvs=21)**](https://www.notion.so/Media-assets-12de7c2fd62b80ce93f5e847f4b7ae21?pvs=21)

[**[Media reading and writing](https://www.notion.so/Media-reading-and-writing-12de7c2fd62b80b18b56fc8244b48693?pvs=21)**](https://www.notion.so/Media-reading-and-writing-12de7c2fd62b80b18b56fc8244b48693?pvs=21)

[**[Media types and utilities](https://www.notion.so/Media-types-and-utilities-12de7c2fd62b806c88b1fb0922bb06b2?pvs=21)**](https://www.notion.so/Media-types-and-utilities-12de7c2fd62b806c88b1fb0922bb06b2?pvs=21)

[**[Video settings](https://www.notion.so/Video-settings-12de7c2fd62b80d3b882c514bd2b66df?pvs=21)**](https://www.notion.so/Video-settings-12de7c2fd62b80d3b882c514bd2b66df?pvs=21)

[**[Audio settings](https://www.notion.so/Audio-settings-12de7c2fd62b80999180c0e0fe16c524?pvs=21)**](https://www.notion.so/Audio-settings-12de7c2fd62b80999180c0e0fe16c524?pvs=21)

[**[Export Presets](https://www.notion.so/Export-Presets-12de7c2fd62b80f3b500e3f07155144b?pvs=21)**](https://www.notion.so/Export-Presets-12de7c2fd62b80f3b500e3f07155144b?pvs=21)

[**[AVFileType](https://www.notion.so/AVFileType-12de7c2fd62b80448834fd3340e67eae?pvs=21)**](https://www.notion.so/AVFileType-12de7c2fd62b80448834fd3340e67eae?pvs=21)

[**[AVAssetExportSession](https://www.notion.so/AVAssetExportSession-12de7c2fd62b8047a70ce88ef7d830a9?pvs=21)**](https://www.notion.so/AVAssetExportSession-12de7c2fd62b8047a70ce88ef7d830a9?pvs=21)

[**[AVAssetImageGenerator](https://www.notion.so/AVAssetImageGenerator-12de7c2fd62b80c7b5f4e946b8da941d?pvs=21)**](https://www.notion.so/AVAssetImageGenerator-12de7c2fd62b80c7b5f4e946b8da941d?pvs=21)

[**[Linear PCM Format Settings](https://www.notion.so/Linear-PCM-Format-Settings-12de7c2fd62b809295bbcbda8ff7be65?pvs=21)**](https://www.notion.so/Linear-PCM-Format-Settings-12de7c2fd62b809295bbcbda8ff7be65?pvs=21)

[[[Format Settings](https://developer.apple.com/documentation/avfoundation/audio_settings/format_settings)](https://developer.apple.com/documentation/avfoundation/audio_settings/format_settings)](https://www.notion.so/Format-Settings-12de7c2fd62b80458f8ee701e2c78431?pvs=21)

[**Sample Rate Conversion Settings** ](https://www.notion.so/Sample-Rate-Conversion-Settings-12de7c2fd62b80e4b743d60856a47403?pvs=21)

[**[Encoder Settings](https://www.notion.so/Encoder-Settings-12de7c2fd62b8097ac8ccf96e2273282?pvs=21)**](https://www.notion.so/Encoder-Settings-12de7c2fd62b8097ac8ccf96e2273282?pvs=21)

[**[Time Pitch Algorithm Settings](https://www.notion.so/Time-Pitch-Algorithm-Settings-12de7c2fd62b80d98647db67fb4df273?pvs=21)**](https://www.notion.so/Time-Pitch-Algorithm-Settings-12de7c2fd62b80d98647db67fb4df273?pvs=21)

[**[Encoder Bit Rate Strategy Values](https://www.notion.so/Encoder-Bit-Rate-Strategy-Values-12de7c2fd62b80318498c56ec0613245?pvs=21)**](https://www.notion.so/Encoder-Bit-Rate-Strategy-Values-12de7c2fd62b80318498c56ec0613245?pvs=21)

[**[Media playback](https://www.notion.so/Media-playback-12de7c2fd62b807a9b78c1316a4ae9a2?pvs=21)**](https://www.notion.so/Media-playback-12de7c2fd62b807a9b78c1316a4ae9a2?pvs=21)

[**[Configuring your app for media playback](https://www.notion.so/Configuring-your-app-for-media-playback-12de7c2fd62b8059a252e378ff2cfd67?pvs=21)**](https://www.notion.so/Configuring-your-app-for-media-playback-12de7c2fd62b8059a252e378ff2cfd67?pvs=21)

[**[Controlling the transport behavior of a player](https://www.notion.so/Controlling-the-transport-behavior-of-a-player-12de7c2fd62b80338343c215367599e2?pvs=21)**](https://www.notion.so/Controlling-the-transport-behavior-of-a-player-12de7c2fd62b80338343c215367599e2?pvs=21)

[**[AVPlayer](https://www.notion.so/AVPlayer-12de7c2fd62b805e9870e0c69610c1b9?pvs=21)**](https://www.notion.so/AVPlayer-12de7c2fd62b805e9870e0c69610c1b9?pvs=21)

[**[AVPlayerItem](https://www.notion.so/AVPlayerItem-12de7c2fd62b802b92e3fd11d73c976d?pvs=21)**](https://www.notion.so/AVPlayerItem-12de7c2fd62b802b92e3fd11d73c976d?pvs=21)

[**[AVPlayerItemTrack](https://www.notion.so/AVPlayerItemTrack-12de7c2fd62b80f7b285c94cdd0cef8b?pvs=21)**](https://www.notion.so/AVPlayerItemTrack-12de7c2fd62b80f7b285c94cdd0cef8b?pvs=21)

[**[AVQueuePlayer](https://www.notion.so/AVQueuePlayer-12de7c2fd62b80b786efc44cef4b28d1?pvs=21)**](https://www.notion.so/AVQueuePlayer-12de7c2fd62b80b786efc44cef4b28d1?pvs=21)

[**[AVPlayerLooper](https://www.notion.so/AVPlayerLooper-12de7c2fd62b80458d3fc57b75c82a97?pvs=21)**](https://www.notion.so/AVPlayerLooper-12de7c2fd62b80458d3fc57b75c82a97?pvs=21)

[**[Offline playback and storage](https://www.notion.so/Offline-playback-and-storage-12de7c2fd62b80f9a8d0e048e8584a57?pvs=21)**](https://www.notion.so/Offline-playback-and-storage-12de7c2fd62b80f9a8d0e048e8584a57?pvs=21)

[**[Capture setup](https://www.notion.so/Capture-setup-12de7c2fd62b8006baa5db1d0fae9ee4?pvs=21)**](https://www.notion.so/Capture-setup-12de7c2fd62b8006baa5db1d0fae9ee4?pvs=21)

[**Audio and video capture** ](https://www.notion.so/Audio-and-video-capture-12de7c2fd62b806fbf68e3de363c5e09?pvs=21)

[**[Audio mixing](https://www.notion.so/Audio-mixing-12de7c2fd62b808aa2cee451da5350bb?pvs=21)**](https://www.notion.so/Audio-mixing-12de7c2fd62b808aa2cee451da5350bb?pvs=21)

[**[Audio playback, recording, and processing](https://www.notion.so/Audio-playback-recording-and-processing-12de7c2fd62b80029cefc98c310d11f0?pvs=21)**](https://www.notion.so/Audio-playback-recording-and-processing-12de7c2fd62b80029cefc98c310d11f0?pvs=21)

[**[Composite assets](https://www.notion.so/Composite-assets-12de7c2fd62b80e89aa3d17de913d380?pvs=21)**](https://www.notion.so/Composite-assets-12de7c2fd62b80e89aa3d17de913d380?pvs=21)

[ **[Audio Engine](https://www.notion.so/Audio-Engine-12de7c2fd62b8073b3a2ea1f8cc934c7?pvs=21)**](https://www.notion.so/Audio-Engine-12de7c2fd62b8073b3a2ea1f8cc934c7?pvs=21)