# MainRepositoryProtocol
- 앱 전반에서 사용하는 데이터를 소유하는 모듈 프로토콜

```swift
public protocol MainRepositoryProtocol {
    var myId: String? { get }
    var number: CurrentValueSubject<String?, Never> { get }
    var host: CurrentValueSubject<Player?, Never> { get }
    var players: CurrentValueSubject<[Player]?, Never> { get }
    var mode: CurrentValueSubject<Mode?, Never> { get }
    var round: CurrentValueSubject<UInt8?, Never> { get }
    var status: CurrentValueSubject<Status?, Never> { get }
    var recordOrder: CurrentValueSubject<UInt8?, Never> { get }
    var records: CurrentValueSubject<[ASEntity.Record]?, Never> { get }
    var answers: CurrentValueSubject<[Answer]?, Never> { get }
    var dueTime: CurrentValueSubject<Date?, Never> { get }
    var selectedRecords: CurrentValueSubject<[UInt8]?, Never> { get }
    var submits: CurrentValueSubject<[Answer]?, Never> { get }

    func connectRoom(roomNumber: String)
    func disconnectRoom()
    
    func postRecording(_ record: Data) async throws -> Bool
    func postResetGame() async throws -> Bool
}
```

# 하위 Repository 프로토콜
- MainRepository의 값을 바인딩하고 가공하여 ViewModel과 밀접하게 관련된 repository protocol
```swift
public protocol AnswersRepositoryProtocol {
    func getAnswers() -> AnyPublisher<[Answer], Never>
    func getAnswersCount() -> AnyPublisher<Int, Never>
    func getMyAnswer() -> AnyPublisher<Answer?, Never>
    func submitMusic(answer: ASEntity.Music) async throws -> Bool
}

public protocol GameStatusRepositoryProtocol {
    func getStatus() -> AnyPublisher<Status?, Never>
    func getRound() -> AnyPublisher<UInt8, Never>
    func getRecordOrder() -> AnyPublisher<UInt8, Never>
    func getDueTime() -> AnyPublisher<Date, Never>
}

public protocol PlayersRepositoryProtocol {
    func getPlayers() -> AnyPublisher<[Player], Never>
    func getHost() -> AnyPublisher<Player, Never>
    func isHost() -> AnyPublisher<Bool, Never>
    func getPlayersCount() -> AnyPublisher<Int, Never>
}

public protocol RecordsRepositoryProtocol {
    func getRecords() -> AnyPublisher<[ASEntity.Record], Never>
    func getRecordsCount(on recordOrder: UInt8) -> AnyPublisher<Int, Never>
    func getHumming(on recordOrder: UInt8) -> AnyPublisher<ASEntity.Record?, Never>
    func uploadRecording(_ record: Data) async throws -> Bool
}

public protocol RoomInfoRepositoryProtocol {
    func getRoomNumber() -> AnyPublisher<String, Never>
    func getMode() -> AnyPublisher<Mode, Never>
    func getRecordOrder() -> AnyPublisher<UInt8, Never>
}

public protocol SelectedRecordsRepositoryProtocol {
    func getSelectedRecords() -> AnyPublisher<[UInt8], Never>
}

public protocol SubmitsRepositoryProtocol {
    func getSubmits() -> AnyPublisher<[Answer], Never>
    func getSubmitsCount() -> AnyPublisher<Int, Never>
    func submitAnswer(answer: Music) async throws -> Bool
}

public protocol AvatarRepositoryProtocol {
    func getAvatarUrls() async throws -> [URL]
    func getAvatarData(url: URL) async -> Data?
}

public protocol RoomActionRepositoryProtocol: Sendable {
    func createRoom(nickname: String, avatar: URL) async throws -> String
    func joinRoom(nickname: String, avatar: URL, roomNumber: String) async throws -> Bool
    func leaveRoom() async throws -> Bool
    func startGame(roomNumber: String) async throws -> Bool
    func changeMode(roomNumber: String, mode: Mode) async throws -> Bool
    func changeRecordOrder(roomNumber: String) async throws -> Bool
    func resetGame() async throws -> Bool
}

public protocol MusicRepositoryProtocol {
    func getMusicData(url: URL) async -> Data?
}

public protocol GameStateRepositoryProtocol {
    func getGameState() -> AnyPublisher<GameState?, Never>
}

public protocol HummingResultRepositoryProtocol {
    func getResult() -> AnyPublisher<
        [(
            answer: Answer,
            records: [ASEntity.Record],
            submit: Answer,
            recordOrder: UInt8
        )],
        Never
    >
    func getRecordData(url: URL) -> Future<Data?, Error>
}
```