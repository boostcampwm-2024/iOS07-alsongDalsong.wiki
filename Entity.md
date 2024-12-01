```swift
struct Room: Codable {
    var number: String?
    var host: Player?
    var players: [Player]?
    var mode: Mode?
    var round: UInt8?
    var status: Status?
    var recordOrder: UInt8?
    var records: [Record]?
    var answers: [Answer]?
    var dueTime: Date?
    var selectedRecords: [UInt8]?
    var submits: [Answer]?
}
```

```swift
enum Status {
    case humming
    case rehumming
    case waiting
    case hint
    case result
}
```

```swift
enum Mode {
    case humming
    case harmony
    case sync
    case instant
    case tts
```


```swift
struct GameState {
    let mode: Mode?
    let recordOrder: UInt8?
    let status: Status?
    let round: UInt8?
    let players: [Player]
}
```

```swift
struct Player {
    var id: String
    var avatarUrl: URL?
    var nickname: String?
    var score: Int?
    var order: Int?
}
```

```swift
struct Record {
    var player: Player?
    var recordOrder: UInt8?
    var fileUrl: URL?
}
```

```swift
struct Answer {
    public var player: Player?
    public var music: Music?
    public var playlist: Playlist?
}
```

```swift
struct Music {
    var id: String?
    var title: String?
    var artist: String?
    var artworkUrl: URL?
    var previewUrl: URL?
    var lyrics: String?
    var artworkBackgroundColor: String?
}
```

```swift
struct Playlist {
    var artworkUrl: URL?
    var title: String?
}
```