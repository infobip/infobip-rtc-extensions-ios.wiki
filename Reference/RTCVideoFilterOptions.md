- [`init(_ mode: RTCVideoFilterMode = .none, _ virtualBackground: CIImage? = nil, _ blurRadius: Int = 30, _ fps: Int = 30)`](#init)
- [`mode: RTCVideoFilterMode`](#mode)
- [`virtualBackground: CIImage?`](#virtual-background)
- [`blurRadius: Int`](#blur-radius)
- [`fps: Int`](#fps)

\
\
<a name="init"></a>

## `init(mode, virtualBackground, blurRadius)`

### Description

This method creates a new instance of `RTCVideoFilterOptions`.

### Arguments

- `mode`: [`RTCVideoFilterMode`](./RTCVideoFilterMode) - Optional enum value representing the desired mode to be used
  for video filtering. The default value is [`.none`](./RTCVideoFilterMode#none).
- `virtualBackground`: [`CIImage?`](https://developer.apple.com/documentation/coreimage/ciimage) - Optional value
  representing the image to be used as the virtual background. This image is applied only when the filter mode is set
  to [`.virtualBackground`](./RTCVideoFilterMode#virtual-background). The default value is `nil` which will not render
  any background image, behaving as if the filter mode were set to `.none`.
- `blurRadius`: [`Int`](https://developer.apple.com/documentation/swift/int) - Optional value representing the
  radius used for blurring the background. It determines the extent of the blurring applied to the image. Specifically,
  the radius defines the distance from each pixel over which the blur effect is calculated. A larger radius results in
  more significant blurring, while a smaller radius produces a subtler effect. Adjusting the radius value will increase
  or decrease the blurring effect, allowing you to customize the visual appearance of the background as needed. This
  radius is used only when the filter mode is set to [`.backgroundBlur`](./RTCVideoFilterMode#background-blur). The
  default value is `30`, which applies a medium level of blur to the background.
- `fps`: [`Int`](https://developer.apple.com/documentation/swift/int) - Optional value representing the desired frame
  rate for the filtered video stream. The default value is 30 frames per second (FPS).

### Returns

- [`RTCVideoFilterOptions`](./RTCVideoFilterOptions) - An instance of
  the `RTCVideoFilterOptions`.

### Example

```swift
// Create an RTCVideoFilterOptions object with mode set to .backgroundBlur, blur radius set to 50 and fps set to 24
let options = RTCVideoFilterOptions(.backgroundBlur, nil, 50, 24)
```

\
\
<a name="mode"></a>

## `mode`

### Description

Writable property that represents the current type of video filtering being applied.

### Returns

- [`RTCVideoFilterMode`](./RTCVideoFilterMode) - The desired mode to be used for video filtering. The default value
  is [`.none`](./RTCVideoFilterMode#none).

### Example

```swift
// Create a RTCVideoFilterOptions object
let options = RTCVideoFilterOptions()

// Set the mode to .backgroundBlur
options.mode = .backgroundBlur

// Retrieve the previously set mode
let mode = options.mode
```

\
\
<a name="virtual-background"></a>

## `virtualBackground`

### Description

Writable property that represents the current image that is being drawn as the background if the filter mode is set
to [`.virtualBackground`](./RTCVideoFilterMode#virtual-background).

### Returns

- [`CIImage?`](https://developer.apple.com/documentation/coreimage/ciimage) - The desired image to be used as the
  virtual background. The default value is `nil`.

### Example

```swift
// Retrieve an image from a URL and create CIImage from it
let url = URL(string: "https://images.unsplash.com/photo-1558882224-dda166733046")
let data = try Data(contentsOf: url!)
let image = CIImage(image: UIImage(data: data))

// Create a RTCVideoFilterOptions object with mode set to .virtualBackground
let options = RTCVideoFilterOptions(.virtualBackground)

// Set the virtual background image to above created image
options.virtualBackground = image

// Retrieve the previously set virtual background image
let virtualBackground = options.virtualBackground
```

\
\
<a name="blur-radius"></a>

## `blurRadius`

### Description

Writable property that represents the current radius used for blurring the background if the filter mode is set
to [`.backgroundBlur`](./RTCVideoFilterMode#background-blur).

### Returns

- [`Int`](https://developer.apple.com/documentation/swift/int) - The desired radius to be used for blurring the
  background. The default value is `30`.

### Example

```swift
// Create a RTCVideoFilterOptions object with mode set to .backgroundBlur
let options = RTCVideoFilterOptions(.backgroundBlur)

// Set the blur radius to 50
options.blurRadius = 50

// Retrieve the previously set blur radius
let blurRadius = options.blurRadius
```

\
\
<a name="fps"></a>

## `fps`

### Description

Writable property that represents the desired frame
rate for the filtered video stream.

### Returns

- [`Int`](https://developer.apple.com/documentation/swift/int) - The desired frame rate for the filtered stream. The
  default value is `30`.

### Example

```swift
// Create an RTCVideoFilterOptions object
let options = RTCVideoFilterOptions()

// Set the fps to 24
options.fps = 24

// Retrieve the previously set fps
let fps = options.fps
```
