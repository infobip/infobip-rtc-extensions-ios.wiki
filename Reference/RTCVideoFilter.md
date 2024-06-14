# `extends` [`VideoFilter`](https://github.com/infobip/infobip-rtc-ios/wiki/VideoFilter)

- [`init(_ options: RTCVideoFilterOptions = RTCVideoFilterOptions())`](#init)
- [`options: RTCVideoFilterOptions`](#options)

\
\
<a name="init"></a>

## `init(options)`

### Description

Creates a new instance of the `RTCVideoFilter`.

### Arguments

- `options`: [`RTCVideoFilterOptions`](./RTCVideoFilterOptions) - Additional optional
  configuration used for setting up the video filter. If not provided, a new instance with default settings will be
  used.

### Returns

- [`RTCVideoFilter`](./RTCVideoFilter) - The created instance
  of `RTCVideoFilter`.

### Example

```swift
// Retrieve an image from a URL and create CIImage from it
let url = URL(string: "https://images.unsplash.com/photo-1558882224-dda166733046")
let data = try Data(contentsOf: url!)
let image = CIImage(image: UIImage(data: data))

// Create a RTCVideoFilterOptions object and set the virtual background image
let options = RTCVideoFilterOptions(.virtualBackground, image)

// Create the RTCVideoFilter object with created options
let videoFilter = RTCVideoFilter(options)
```

\
\
<a name="options"></a>

## `options`

### Description

Writable property that represents the additional options used for configuring video filtering. These options can include
settings such as background image selection, blur intensity, or any other parameters relevant to the video filter's
functionality.

### Returns

- [`RTCVideoFilterOptions`](./RTCVideoFilterOptions) - The additional options used to
  customize the behavior of the video filter. If not provided, a new instance with default settings will be used.

### Example

```swift
// Create a RTCVideoFilterOptions object with mode set to .backgroundBlur
let options = RTCVideoFilterOptions(.virtualBackground)

// Set the options to created options
videoFilter.options = options

// Retrieve the previously set options
let videoFilterOptions = videoFilter.options
```
