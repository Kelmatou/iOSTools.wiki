## AudioPlayer

### Delegates

```
protocol AudioPlayerDelegate: class {
  
  @objc optional func queueUpdated(_ player: AudioPlayer, queue: [String])
  @objc optional func willStartPlaying(_ player: AudioPlayer, song: String)
  @objc optional func didFinishPlaying(_ player: AudioPlayer, song: String)
  @objc optional func didReachEndOfQueue(_ player: AudioPlayer)
  @objc optional func didChangeVolume(_ player: AudioPlayer, newVolume: Float)
  @objc optional func didPause(_ player: AudioPlayer, song: String)
  @objc optional func didStop(_ player: AudioPlayer)
  @objc optional func didReplay(_ player: AudioPlayer, song: String)
  @objc optional func didMoveForward(_ player: AudioPlayer, song: String?)
  @objc optional func didMoveRewind(_ player: AudioPlayer, song: String)
}
```

### Nested Types

```
enum PlayerState {
    case Playing // Audio is being played
    case Paused  // Audio is stoped but player is ready to play()
    case Stoped  // Audio is stoped, player may be ready or not. Must call prepareCurrentSong()
  }
```

### Properties

* `weak var delegate: AudioPlayerDelegate?`
* `var songQueue: AudioQueue`
* `var autoPlay: Bool`
* `private(set) var status: PlayerState`

### Inits

* `init(withSongs: [String] = [], autoPlay: Bool = true)`

### Methods

* `func play()`
* `func replay()`
* `func stop()`
* `func pause()`
* `func fastRewind()`
* `func fastFoward()`
* `func setVolume(_ volume: Float)`

***

### Definitions

***

## AudioQueue

### Delegates

```
protocol AudioPlayerQueueDelegate: class {
  
  func queueUpdate(_ audioQueue: AudioQueue, queue: [String])
  func currentSongRemoved(_ audioQueue: AudioQueue, song: String)
}
```

### Nested Types

```
enum IndexMove {
    case Prev
    case Next
  }
```

### Properties

* `private(set) var songQueue: [AudioSong]`
* `private(set) var currentSong: Int`
* `var canLoop: Bool`

### Inits

* `init(songs: [String] = [])`

### Methods

* `func getCurrentSongName() -> String?`
* `func getCurrentSongURL() -> URL?`
* `@discardableResult func setCurrentSong(_ move: IndexMove, allowLoop: Bool? = nil) -> Bool`
* `func setCurrentSong(at index: Int)`
* `func append(_ song: String)`
* `func append(_ songs: [String])`
* `func insert(_ song: String, at index: Int)`
* `func removeAll()`
* `func remove(at index: Int)`
* `func remove(named: String, firstOnly: Bool = false)`
* `func moveSong(at src: Int, to dst: Int)`
* `func shuffle()`
* `func currentIsFirstSong() -> Bool`
* `func currentIsLastSong() -> Bool`
* `func isEmpty() -> Bool`
* `func clean()`

***

### Definitions

***

## AudioSong

### Properties

* `var name: String`
* `var removed: Bool`

### Inits

* `init(_ name: String)`

### Statics

* `func toStringArray(_ songs: [AudioSong]) -> [String]`

***

### Definitions
