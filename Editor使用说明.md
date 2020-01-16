# Photo

## 初始化

`PhotoEditor` 有两个初始化方法，这两个初始化方法的设计与 `Picker` 相同，不再赘述。

在初始化方法中，需要传入 `photo` 参数，其参数类型为 `EditorPhotoResource`。

`EditorPhotoResource` 是一个协议，符合这个协议的类，都可以作为参数传入，协议声明如下：

```swift
protocol EditorPhotoResource {
    func loadImage(completion: @escaping (Result<UIImage, AnyImageError>) -> Void)
}
```

目前有 3 个类遵守 `EditorPhotoResource` 协议：

- UIImage
- URL（仅限于本地 URL）
- PHAsset



## 马赛克

马赛克的配置项是 `enum`，声明如下：

```swift
/// 马赛克样式
enum EditorPhotoMosaicOption: Equatable {
    /// 默认马赛克
    case `default`
    /// 自定义马赛克
    case custom(icon: UIImage?, mosaic: UIImage)
    
    static var colorful: EditorPhotoMosaicOption {
        return .custom(icon: nil, mosaic: BundleHelper.image(named: "CustomMosaic")!)
    }
}
```

马赛克的原理其实就是在原图上再叠加一层透明的马赛克图片，待用户手势滑过后，将滑过的部分显示出来，就达到了马赛克的效果了。所以基于这个的原理，我们可以通过 `.custom` 自定义马赛克的样式。

另外如果使用了 `.default` 样式的马赛克一定要注意图片的大小，如果图片太大会导致生成马赛克图片的时间要很久。



## 输入文本

输入文本的配置项是 `struct`，声明如下：

```swift
/// 输入文本颜色
struct EditorPhotoTextColor: Equatable {
    /// 主色
    let color: UIColor
    /// 辅色
    let subColor: UIColor
}
```

输入文本的功能效果与微信相同，有非高亮和高亮两种状态，所以需要两个颜色。

- 非高亮：无背景色，文本颜色使用 `color`。
- 高亮：背景色使用 `color`，文本颜色使用 `subColor`。



## 缓存

在配置项中有一个缓存配置项：

```swift
var cacheIdentifier: String = ""
```

如果设置了这个配置项，每次操作的行为都会被记录下来，下次再进入 `Editor` 会读取操作记录并复原。如果你试过从 `Picker → Editor` 进行编辑，退出再进入编辑，你会发现上次编辑过的内容是可以撤销的，这就是缓存的效果。

**注意**：由于缓存是会写入磁盘的，所以缓存字符串中不允许包含 `/` 字符。

### 删除缓存

删除缓存需要使用 `ImageEditorCache` 类中的静态方法，我们提供了两种删除缓存的方法：

```swift
final class ImageEditorCache {
    static func clearDiskCache(id: String) // 删除指定缓存
    static func clearImageEditorCache()    // 删除所有图片编辑的缓存
}

// 调用
ImageEditorCache.clearDiskCache("cache_id")
ImageEditorCache.clearImageEditorCache()
```



# Video

## 初始化

`VideoEditor` 的初始化方法与 `PhotoEditor` 类似，需要传入 `video` 参数，其参数类型为 `EditorVideoResource`。

`EditorVideoResource` 是一个协议，符合这个协议的类，都可以作为参数传入，协议声明如下：

```swift
protocol EditorVideoResource {
    func loadURL(completion: @escaping (Result<URL, AnyImageError>) -> Void)
}
```

目前有 3 个类遵守 `EditorVideoResource` 协议：

- URL（仅限于本地 URL）
- PHAsset

