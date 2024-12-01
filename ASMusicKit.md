# ASMusicAPI
## 음악 검색
- text에 대한 검색 결과를 최대 maxCount개만큼 offset 페이지에서 가져오는 함수
```swift
func search(for text: String, _ maxCount: Int = 10, _ offset: Int = 0) async throws -> [Music]
```
