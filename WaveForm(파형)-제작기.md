![IMG_3192.PNG](https://prod-files-secure.s3.us-west-2.amazonaws.com/a498922c-6656-4da5-aeeb-25ad11d55a56/8632fd0b-a301-46ee-ad0f-0b0d8fcf142d/IMG_3192.png)

대충 녹음 시에 이런 파형을 그리는 뷰를 원했습니다!

## 근데 이거 어떻게 그리죠?

애플 네이티브 앱에서도 파형을 그리고 있고, 다른 앱에서도 파형을 그리는 걸로 봐서는…

뭔가를 지원하는 듯 한데….

### 먼저 recorder 객체에서 측정 데이터를 생성할 수 있게…

```swift
recorder.isMeterEnabled = true
```

### 그럼 측정 데이터는 어떻게 얻죠?

```swift
let power = recorder.averagePower(forChannel: 0)
```

각 채널로 들어온 평균 dB를 측정해줌!

### 그럼 이걸 print 해보면?

-70, -70, -70, -70 …

계속 -70만 뜬다….

### 업데이트가 안 되나?

```swift
recorder.updateMeters()
```

정답… recorder의 모든 채널에 대한 평균 입력값을 재계산해서 업데이트해준다.

### 이걸 이제 출력하면?

-40, -32, -35, -50, -100 …

왜? 음수일까요?

## 디지털에서의 dB

디지털에서의 dB은 dBfs의 보통 의미합니다.

이때, 오디오가 지원하는 비트 수에 따라 dBfs의 범위가 달라지는데요.

- **16비트 오디오**: 최대 0 dBFS, 최소 -96 dBFS
- **24비트 오디오**: 최대 0 dBFS, 최소 -144 dBFS
- **32비트 오디오**: 최대 0 dBFS, 최소 -192 dBFS (이론적으로, 실제로는 잘 사용되지 않음)

iOS 최신 기종은 24비트를 지원하고 있습니다!

0이면 정말 잘 들리는 거고, 낮을수록 안 들리는 소리라는 의미가 됩니다.

## -144 ~ 0 … 범위가 너무 넓다….

이 값들로 파형 높이를 어찌저찌 해야하는데 너무 많지 않나요?

절댓값으로 돌려서 어찌저찌 하면 될 것 같지만 뭔가가 있을 것 같고…

### dB의 계산식

![스크린샷 2024-11-22 오후 12.47.29.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a498922c-6656-4da5-aeeb-25ad11d55a56/0c51a694-1daa-4d9f-a4a1-b075934679e6/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-22_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_12.47.29.png)

여기서 주목할 것은 P /  Pref 입니다.

P는 측정된 음압, Pref는 기준이 되는 음압입니다. (어려운 건 넘어가죠)

그럼 이 분수는 0과 1사이의 값이 되겠네요? 비율이니까?

### 역계산 드가자~

10^(dB/20) = P / Pref

```swift
let newAmplitude = pow(10.0, averagePower / 20.0)
```

이걸 파형 높이를 그릴 때 적용해서 사용하면 되겠죠?

```swift
let newAmplitude = 1.1 * pow(10.0, averagePower / 20.0)
```

이 때, 1.1도 곱해줍니다. 너무 작은 소리라도 파형에 증폭되어 감지될 수 있게!

```swift

    private func computeNewPath(for layer: CAShapeLayer, with amplitude: CGFloat) -> CGPath {
        let width = self.columnWidth ?? 8.0
        let maxHeightGain = self.bounds.height - 3 * width
        let heightGain =  maxHeightGain * amplitude
        let newHeight = width + heightGain
        let newOrigin = CGPoint(x: layer.path?.boundingBox.origin.x ?? 0,
                                y: (layer.superlayer?.bounds.midY ?? 0) - (newHeight / 2))
        let newSize = CGSize(width: width, height: newHeight)
        
        return UIBezierPath(roundedRect: CGRect(origin: newOrigin, size: newSize), cornerRadius: width / 2).cgPath
    }
    
    fileprivate func updateVisualizerView(with amplitude: CGFloat) {
        guard self.columns.count == numOfColumns else { return }
        self.amplitudesHistory.append(amplitude)
        self.amplitudesHistory.removeFirst()
        
        for i in 0..<self.columns.count {
            self.columns[i].path = computeNewPath(for: self.columns[i], with: self.amplitudesHistory[i])
        }
    }
```

코드에 대해 간략하게 설명하자면 …

현재까지 기록된 amplitude들을 기반으로 파형 뷰에 그려진 각 파형 셀들의 높이를 그리고,

새로운 amplitude가 들어오면 amplitude 배열에서 오래된 amplitude를 지워버리고 새로운 녀석을 넣어 새로 파형을 그려줍니다.

# 짜잔!

![ScreenRecording_11-22-2024 12-57-53_1.gif](https://prod-files-secure.s3.us-west-2.amazonaws.com/a498922c-6656-4da5-aeeb-25ad11d55a56/41b5c941-312e-493d-9844-4ee5e49f80a7/ScreenRecording_11-22-2024_12-57-53_1.gif)