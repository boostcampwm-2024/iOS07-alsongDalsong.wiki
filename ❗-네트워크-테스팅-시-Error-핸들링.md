ASNetworkManager를 테스트하고 있습니다. 문제가 되는 부분은 오류가 발생하는 validate 부분인데, URLSession에서 response가 오지 않거나 HTTPURLResponse 타입캐스팅이 되지 않는 response인 경우 responseError를 던집니다.

<img width="1639" alt="image19" src="https://github.com/user-attachments/assets/7d52711a-be64-4ead-8876-7f185e420c68">

테스트 함수는 다음과 같습니다.

<img width="1624" alt="image20" src="https://github.com/user-attachments/assets/ae5a52ad-44d6-47d9-9499-955db8fe98e7">

```swift
    @Test func NetworkMager_잘못된_응답() async throws {
        MockURLSession.testData = nil
        MockURLSession.testResponse = nil
        _ = try await networkManager.sendRequest(to: endpoint)
        #expect(throws: ASNetworkErrors.self) {
            try print("")
        }
    }
```

MockURLSession은 요청이 들어오면 testResponse를 돌려줍니다. 

이때 response가 nil이기 때문에 ASNetworkErrors.responseError가 반드시 일어나게 됩니다.

이 오류를 잡아내기 위해서는 #expect(throws: Error)를 거치면 됩니다.

하지만 후행 클로저 안에 들어가는 게 “에러를 잡고 난 뒤”라고 생각해 print문만 넣었더니 계속해서 테스트가 중단되고 ASNetworkManager에서 오류가 났습니다.

이 글을 쓰면서 깨달음을 얻어서… 에러를 예상하는 함수는 클로저 안에 넣어야 한다는 것을 깨달았습니다.

```swift
    @Test func NetworkMager_잘못된_응답() async throws {
        MockURLSession.testData = nil
        MockURLSession.testResponse = nil

        await #expect(throws: ASNetworkErrors.self, performing: {
            _ = try await networkManager.sendRequest(to: endpoint)
        })
    }
```

성공!!!