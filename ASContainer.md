# DIContainer
- 의존성 주입을 담당하는 객체
```swift
class DIContainer: Registerable, Resolvable {
    @MainActor public static let shared = DIContainer()
}
```
# Registerable
- 의존성을 등록하는 프로토콜
```swift
public protocol Registerable {
    func register<T>(_ type: T.Type, factory: @escaping (Resolvable) -> T)
    func register<T>(_ type: T.Type, _ object: T)
    func registerSingleton<T>(_ type: T.Type, factory: @escaping (Resolvable) -> T)
    func registerSingleton<T>(_ type: T.Type, _ object: T)
}
```
# Resolvable
- 등록된 의존성으로 인스턴스를 반환하는 프로토콜
```swift
public protocol Resolvable {
    func resolve<T>(_ type: T.Type) -> T
}
```