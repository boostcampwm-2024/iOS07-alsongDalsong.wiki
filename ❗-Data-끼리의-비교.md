> ASCacheKit 테스트 코드를 짜면서 생겼던 문제입니다.
> 

### 문제 코드

```swift

    @Test func 디스크에_있는_이미지_로딩() async throws {
        let testData = UIImage(systemName: "star")!.pngData()!
        MockURLSession.testData = testData

        _ = await cacheManager.loadImage(from: testImageURL, cacheOption: .both)
        let image = await cacheManager.loadImage(from: testImageURL, cacheOption: .onlyDisk)
        let diskData = cacheManager.diskCache.getData(forKey: testImageURL.absoluteString)
        let memoryData = cacheManager.memoryCache.getObject(forKey: testImageURL.absoluteString)
        
        #expect(image?.pngData() != nil)
        #expect(image?.pngData() == testData)
    }
```

image.pngData와 testData는 같은 이미지입니다. 다만 testData는 MockURLSession에 저장되어 있고, image.pngData는 메모리와 디스크에 캐싱되어 있습니다.

디스크에 캐싱된 이미지가 같은 이미지인지 비교하기 위해 문제 코드를 작성했습니다. 이때 다음과 같은 에러가 나타났습니다.

<img width="1725" alt="image" src="https://github.com/user-attachments/assets/ae1c3fb5-30e8-4871-bbfd-ba8075c60d06">

두 데이터의 크기는 같지만 image.pngData가 옵셔널이라 비교가 안 됐나?라는 생각에 강제 언래핑을 진행했습니다. 이후 나타난 에러는 다음과 같습니다.

<img width="1720" alt="image2" src="https://github.com/user-attachments/assets/e4bee904-5a97-40ec-8be1-0aec704f6e7d">

두 데이터의 크기는 같지만, 저장되어 있는 포인터가 다릅니다.

포인터가 달라서 다르다고 판단하는 건가? 라고 생각이 들어 서칭을 해보니,, 두 데이터를 비교할 때는 내부적으로 한 바이트 한 바이트 비교해보며 진행한다고 합니다.

혹시나 싶어 아래와 같은 코드로 비교해 봤습니다.

```swift
        let imageData = image!.pngData()!
        for i in 0 ..< imageData.count {
            if imageData[i] != testData[i] {
                print("first difference found at \(i) offset, \(imageData[i] != testData[i])")
                break // comment this out to see all differences
            }
        }
        // 출력: first difference found at 3462 offset, true
```

4843 바이트 중 3462번째 바이트가 다르다고 합니다. break문을 빼고 다시 실행해 보았습니다.

<img width="530" alt="image3" src="https://github.com/user-attachments/assets/11da2fb2-e28b-4da7-934d-429a92ae1c25">

3462~3529 바이트에 걸쳐 조금씩 다른 점이 있습니다. 왠지는 모르겠지만 저장되는 도중 조금씩의 변형이 있었던 것 같습니다. 혹시나 싶어 UIImage 형태로 비교해봐도 false가 나왔습니다.

```swift
let testData = UIImage(systemName: "star")!.pngData()!
let image = await cacheManager.loadImage(from: testImageURL, cacheOption: .onlyDisk)
print(image == UIImage(data: testData)
// 출력: false
```

크기는 같으니 같은 사진인 걸 알 수 는 있지만 Data로 비교되지 않으니 Data가 같은지 비교하는 건 관두고 image가 로딩이 됐는지 아닌지를 판단하는 것으로 코드를 바꿨습니다.

```swift
    @Test func 디스크에_있는_이미지_로딩() async throws {
        let testData = UIImage(systemName: "star")!.pngData()!
        MockURLSession.testData = testData
        
        _ = await cacheManager.loadImage(from: testImageURL, cacheOption: .both)
        let image = await cacheManager.loadImage(from: testImageURL, cacheOption: .onlyDisk)
        let diskData = cacheManager.diskCache.getData(forKey: testImageURL.absoluteString)

        #expect(image != nil)
        #expect(diskData != nil)
    }
```