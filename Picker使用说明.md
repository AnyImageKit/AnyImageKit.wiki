## 初始化

`Picker` 有两个初始化方法：

```swift
convenience init(options: PickerOptionsInfo, delegate: ImagePickerControllerDelegate)
required init(options: PickerParsedOptionsInfo, delegate: ImagePickerControllerDelegate)
```

第一个方法中的 `PickerOptionsInfo` 是枚举数组的别名，这个枚举数组就是各种配置项，其申明如下：

```swift
typealias PickerOptionsInfo = [PickerOptionsInfoItem]
```

第二个方法中的 `PickerParsedOptionsInfo` 是一个 `Struct` 可以用上面的枚举数组 `PickerOptionsInfo` 来初始化该对象。

这两个初始化方法没有很大的区别，可以根据自己的喜好选择。

**特别说明**：当使用枚举数组时，如果要更新配置项，需要使用 `update` 方法，示例：

```swift
var options: PickerOptionsInfo = [.photoMaxWidth(1000)]
options.update(.photoMaxWidth(1500))
```

**注**：别的模块的初始化设计与 `Picker` 完全相同，都提供两个初始化方法。



## 可选择的资源类型（SelectOption）

`Picker` 可选择的类型一共有 4 种：

```swift
struct PickerSelectOption: OptionSet {
    static let photo = PickerSelectOption(rawValue: 1 << 0)
    static let video = PickerSelectOption(rawValue: 1 << 1)
    static let photoGIF = PickerSelectOption(rawValue: 1 << 2)
    static let photoLive = PickerSelectOption(rawValue: 1 << 3)
}
```

其中 `GIF` 和 `Live Photo` 都归属于 `Photo` 类别下，属于 `Photo` 的子项。

当设置资源类型为 `Photo` 时，`GIF` 和 `Live Photo` 类型的资源会作为普通图片展示出来。

当设置资源类型为 `Photo + GIF` 时，`GIF` 类型的资源会动。

当设置资源类型为 `Photo + Live Photo` 时，`Live Photo` 类型的资源长按会播放视频并拥有特定标识。



## 原图

首先说明一点，`Picker` 的回调方法中**不会**把原始图片返回，因为原始图片的太大（3-10MB不等）。考虑到性能原因我们会对图片进行压缩后再返回，所以在回调方法中获取到的图片都是经过压缩的，但是我们提供了获取原图的方法（后面会介绍），下面我们先来介绍一下在配置项中的两个参数：

```swift
var photoMaxWidth: CGFloat = 800
var largePhotoMaxWidth: CGFloat = 1200
```

`photoMaxWidth` 是**未选中原图时**导出的图片最大尺寸。

`largePhotoMaxWidth` 是**选中原图时**导出的图片最大尺寸。

#### 举个例子

对于**普通图片**，使其**长边**小于等于指定值。

一张截图的尺寸是：1125x2436

未选中原图时导出的尺寸是：369x800

选中原图时导出的尺寸是：554x1200



对于**长图**来说（宽高比超过 2.5），使其**短边**小于等于指定值。

长图尺寸是：828x7951

未选中原图时导出的尺寸是：800x7682

选中原图时导出的尺寸是：828x7951



### 获取原图

在 `Picker` 的回调方法中，我们会将 `Asset` 对象返回，在该对象中我们提供了两个获取原图的方法：

```swift
func fetchPhotoData(options: PhotoDataFetchOptions = .init(), completion: @escaping PhotoDataFetchCompletion) -> PHImageRequestID

func fetchPhotoURL(options: PhotoURLFetchOptions = .init(), completion: @escaping PhotoURLFetchCompletion) -> PHImageRequestID
```

这两个获取原图方法的区别是：

- `fetchPhotoData` 的回调结果是 `Data` 类型。
- `fetchPhotoURL` 的回调结果是 `URL` 类型，你可以在配置项中指定图片临时存放的位置，默认位置是沙盒中的 `tmp` 文件夹。



## 视频

我们在 `Asset` 对象中提供了两个获取视频的方法：

```swift
func fetchVideo(options: VideoFetchOptions = .init(), completion: @escaping VideoFetchCompletion) -> PHImageRequestID

func fetchVideoURL(options: VideoURLFetchOptions = .init(), completion: @escaping VideoURLFetchCompletion) -> PHImageRequestID
```

这两个获取视频方法的区别是：

- `fetchVideo` 的回调结果是 `AVPlayerItem` 类型，可直接用于播放。
- `fetchVideoURL` 的回调结果是 `URL` 类型，你可以在配置项中指定图片临时存放的位置，默认位置是沙盒中的 `tmp` 文件夹。
