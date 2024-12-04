## 도입 배경

### 기존 구조의 문제점

- **객체의 생성 시점과 주입 시점이 뒤죽박죽 섞이게 됨**
    - 협업 과정에서 객체의 생성과 주입이 명확히 분리되지 않아 코드의 가독성과 유지보수성이 저하되는 문제가 발생했습니다.
- **여러 뷰 모델에서 Repository를 직접 인스턴스화하여 코드가 강하게 결합됨**
    - 직접 인스턴스화를 하면 특정 구현에 의존하게 되어 코드의 유연성이 떨어지고 변경에 취약해졌습니다.
    
    ```swift
    // 위와 같은 코드는 직접 인스턴스화를 통해 종속성을 관리하고 있어 테스트와 유지보수가 어렵습니다.
    let musicRepository = MusicRepository(
        firebaseManager: ASFirebaseManager(),
        networkManager: ASNetworkManager(cacheManager: ASCacheManager())
    )
    ```
    
- **테스트 시 실제 구현체 대신 모킹된 객체를 주입받아야 하지만, 직접 인스턴스화를 사용하여 어려움.**
    - 실제로 결과 화면을 구현해야 했으나, 아직 서버에 데이터가 구축되지 않은 상황이라 목 데이터를 통해 테스트하기 힘들었습니다.

## 해결 방법

> DI Container를 도입하자.
> 

**객체 생성과 주입을 통일시키기 위한 의존성 관리 객체의 필요성을 느꼈고,** DI 컨테이너를 사용하면 모든 의존성은 DI 컨테이너를 통해 중앙에서 관리되고, 의존성은 인터페이스나 프로토콜을 통해 주입되므로, 특정 구현체에 대한 의존성이 줄어듭니다.  

프로젝트에서 DI 컨테이너를 도입하기 위해 `DIContainer` 클래스를 구현하고, 다양한 레포지토리와 매니저들을 등록하였습니다. 아래는 DI 컨테이너의 기본 구조와 레포지토리 어셈블리 등록 예시입니다.

```swift

// Container Module
// DIContainer.swift
public protocol Registerable {
    func register<T>(_ type: T.Type, factory: @escaping (Resolvable) -> T)
    func register<T>(_ type: T.Type, _ object: T)
}

public protocol Resolvable {
    func resolve<T>(_ type: T.Type) -> T
}

public protocol Assembly {
    func assemble(container: Registerable)
}

public final class DIContainer: Registerable, Resolvable {

    @MainActor public static let shared = DIContainer()
    private init() {}

    private var factories = [String: (Resolvable) -> Any]()

    public func register<T>(_ type: T.Type, factory: @escaping (Resolvable) -> T) {
        let key = String(describing: type)
        factories[key] = factory
    }

    public func register<T>(_ type: T.Type, _ object: T) {
        let key = String(describing: type)
        factories[key] = { _ in object }
    }

    public func resolve<T>(_ type: T.Type) -> T {
        let key = String(describing: type)
        guard let factory = factories[key], let instance = factory(self) as? T else {
            fatalError("No registered entry for \(key)")
        }
        return instance
    }
}

```

```swift
// Repository Module
// RepositoryAssembly.swift
import ASContainer
import ASNetworkKit

public struct RepositoryAssembly: Assembly {
    public init() {}

    public func assemble(container: Registerable) {

        container.register(MainRepositoryProtocol.self) { r in
            let databaseManager = r.resolve(ASFirebaseDatabaseProtocol.self)
            return MainRepository(
                databaseManager: databaseManager
            )
        }

        container.register(PlayersRepositoryProtocol.self) { r in
            let mainRepository = r.resolve(MainRepositoryProtocol.self)
            return PlayersRepository(
                mainRepository: mainRepository
            )
        }

        // 추가 레포지토리 등록...
    }
}

```

## 마주한 문제 및 해결 방안

### 문제 상황

DI 컨테이너를 도입하면서 기존 구조였던, 하나의 주 레포지토리를 만들고, 다른 하위 레포지토리들이 주 레포지토리를 의존하도록 등록했습니다.

하지만 정상적으로 데이터가 뷰모델까지 흐르지 않는 문제가 발생했습니다. 디버깅을 통해 다음과 같은 원인을 발견했습니다.

- **원인:** `MainRepository`의 인스턴스가 여러 개 존재하게 되어 `send()`를 호출하는 `MainRepository`와 구독하는 `MainRepository`가 서로 다른 인스턴스였음.
- **결과:** 뷰모델이 갖고 있는 주 레포지토리와 서브 레포지토리가 각각 다른 `MainRepository` 인스턴스를 참조하게 되어 데이터 흐름이 정상적으로 이루어지지 않음.

### 문제의 코드

현재 DI 컨테이너는 Resolve할 때마다 새로 객체를 생성하는 방식으로 동작하고 있었습니다. 이로 인해 싱글톤으로 유지되어야 하는 `MainRepository`가 여러 개 생성되었습니다.

```swift
public struct RepositoryAssembly: Assembly {
    public init() {}

    public func assemble(container: Registerable) {

        container.register(MainRepositoryProtocol.self) { r in
            let databaseManager = r.resolve(ASFirebaseDatabaseProtocol.self)
            return MainRepository(
                databaseManager: databaseManager
            )
        }

        container.register(PlayersRepositoryProtocol.self) { r in
            let mainRepository = r.resolve(MainRepositoryProtocol.self)
            return PlayersRepository(
                mainRepository: mainRepository
            )
        }

        // 추가 레포지토리 등록...
    }
}

```

### 해결 방안

`MainRepository`는 하나의 인스턴스만 존재해야 하는 싱글톤 객체입니다. 이를 해결하기 위해 DI 컨테이너를 수정하여 싱글톤 객체을 등록하고, Resolve할 때 동일한 인스턴스를 반환하도록 변경했습니다.

### DIContainer 수정

```swift

public protocol Registerable {
    func register<T>(_ type: T.Type, factory: @escaping (Resolvable) -> T)
    func register<T>(_ type: T.Type, _ object: T)
    func registerSingleton<T>(_ type: T.Type, factory: @escaping (Resolvable) -> T)
    func registerSingleton<T>(_ type: T.Type, _ object: T)
}

```

싱글톤 등록 및 Resolve 시 확인

```swift
container.registerSingleton(MainRepositoryProtocol.self) { r in
    let databaseManager = r.resolve(ASFirebaseDatabaseProtocol.self)
    return MainRepository(
        databaseManager: databaseManager
    )
}

```

이렇게 수정함으로써 `MainRepository`는 DI 컨테이너 내에서 단일 인스턴스로 관리되며, Resolve할 때마다 동일한 인스턴스를 반환하게 되었습니다. 이를 통해 `send()`와 구독이 동일한 `MainRepository` 인스턴스를 참조하게 되어 데이터 흐름이 정상적으로 이루어졌습니다.

### 테스트 환경에서의 활용 사례

DI 컨테이너 도입 후, 실제 구현체 대신 모킹된 객체를 주입하여 테스트를 수행할 수 있었습니다. 예를 들어, `HummingResultRepositoryProtocol`을 구현한 `LocalHummingResultRepository`를 생성하여 서버 데이터 구축 전에도 안정적인 테스트가 가능해졌습니다.

```swift

public final class LocalHummingResultRepository: HummingResultRepositoryProtocol {
    private let storageManager: ASFirebaseStorageProtocol
    private let networkManager: ASNetworkManagerProtocol
    
    public init (
        storageManager: ASFirebaseStorageProtocol,
        networkManager: ASNetworkManagerProtocol
    ) {
        self.storageManager = storageManager
        self.networkManager = networkManager
    }
    
    public func getResult() -> AnyPublisher<[(answer: Answer, records: [ASEntity.Record], submit: Answer, recordOrder: UInt8)], Never> {
        let tempAnswers = [Answer.answerStub1, Answer.answerStub2, Answer.answerStub3, Answer.answerStub4]
        let tempRecords = [
            ASEntity.Record.recordStub1_1, ASEntity.Record.recordStub1_2, ASEntity.Record.recordStub1_3,
            ASEntity.Record.recordStub2_1, ASEntity.Record.recordStub2_2, ASEntity.Record.recordStub2_3,
            ASEntity.Record.recordStub3_1, ASEntity.Record.recordStub3_2, ASEntity.Record.recordStub3_3,
            ASEntity.Record.recordStub4_1, ASEntity.Record.recordStub4_2, ASEntity.Record.recordStub4_3,
        ]
        let tempSubmits = [Answer.answerStub1, Answer.answerStub2, Answer.answerStub3, Answer.answerStub4]
        
        return Just(tempAnswers.map { answer in
            let relatedRecords = getRelatedRecords(for: answer, from: tempRecords, count: tempAnswers.count)
            let relatedSubmit = getRelatedSubmit(for: answer, from: tempSubmits)
            
            return (answer: answer, records: relatedRecords, submit: relatedSubmit, recordOrder: 0)
        })
        .receive(on: DispatchQueue.main)
        .eraseToAnyPublisher()
    }

```

## 결론

처음 고민했었던 객체의 생성과 주입 시점을 명확하게 파악할 수 있었고, 프로토콜을 통해 결합도를 낮추어 테스트하기도 좋았습니다.

초기 도입 시 몇 가지 문제에 직면했지만, 컨테이너의 기능을 확장하고 적절히 수정함으로써 문제를 해결할 수 있었습니다.