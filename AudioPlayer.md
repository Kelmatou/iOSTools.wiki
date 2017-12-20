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

enum AudioUsage {
    case Foreground // Audio will be heard even in silent mode
    case Background // Audio will be heard only if silent mode is disabled. When possible, use it!
  }
```

### Properties

* `weak var delegate: AudioPlayerDelegate?`
* `var songQueue: AudioQueue`
* `var autoPlay: Bool`
* `var audioUsage: AudioUsage`
* `private(set) var status: PlayerState`

### Inits

* `init(withSongs: [String] = [], autoPlay: Bool = true, audioUsage: AudioUsage = .Foreground)`

### Methods

* `func play()`
* `func replay()`
* `func stop()`
* `func pause()`
* `func fastRewind()`
* `func fastFoward()`
* `func setVolume(_ volume: Float)`
* `func setCurrentTime(_ time: TimeInterval)`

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

* `private(set) var songs: [AudioSong]`
* `private(set) var currentSong: Int`
* `var canLoop: Bool`

### Inits

* `init(songs: [String] = [])`
* `init(audioSongs: [AudioSong])`

### Methods

* `func getCurrentSongName() -> String?`
* `func getCurrentSongFile() -> String?`
* `func getCurrentSongURL() -> URL?`
* `@discardableResult func setCurrentSong(_ move: IndexMove, allowLoop: Bool? = nil) -> Bool`
* `func setCurrentSong(at index: Int)`
* `func append(_ song: String)`
* `func append(_ song: AudioSong)`
* `func append(_ songs: [String])`
* `func append(_ songs: [AudioSong])`
* `func insert(_ song: String, at index: Int)`
* `func insert(_ song: AudioSong, at index: Int)`
* `func removeAll()`
* `func remove(at index: Int)`
* `func remove(named: String, firstOnly: Bool = false)`
* `func moveSong(at src: Int, to dst: Int)`
* `func shuffle()`
* `func currentIsFirstSong() -> Bool`
* `func currentIsLastSong() -> Bool`
* `func isEmpty() -> Bool`

***

### Definitions

***

## AudioSong

### Properties

* `var name: String`
* `var filename: String`

### Inits

* `init(_ filename: String, named: String? = nil)`

***

### Definitions

* `var name: String`: The name of the song.

* `var filename: String`: The file containing audio song.

* `init(_ filename: String, named: String? = nil)`: Create a new AudioSong object from a **filename**. Parameter **named** will specified song's name. If not specified, iOSTools will try to get last component from file's path. If it failed, song's name will be the same as **filename**.

***

## AudioTrack

### Properties

* `private(set) var name: String`
* `private(set) var filename: String`

***

### Definitions

* `private(set) var name: String`: The name of the track.

* `private(set) var filename: String`: The file containing audio track.

### Note

AudioTrack objects internally contain a 'removed' field. If this boolean is set to 'true', it'll never be played by an AudioPlayer.