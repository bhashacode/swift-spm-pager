# Pager

[![Language](https://img.shields.io/badge/swift-5.9%2B-green.svg)](https://swift.org)

Pager is a lightweight UIKit library for implementing sliding tab view controllers.

This fork is maintained as a Swift Package Manager package only. CocoaPods support and the legacy sample Xcode project have been removed.

## Requirements

- iOS 15.6 or later at runtime
- Xcode 15 or later recommended
- Swift Package Manager

> Swift Package Manager cannot express iOS 15.6 exactly in `Package.swift`, so the package manifest declares `.iOS(.v15)`. Consumers should still treat iOS 15.6 as the supported minimum runtime for this fork.

## Installation

### Swift Package Manager

In Xcode:

1. Open your project.
2. Go to File > Add Package Dependencies.
3. Enter this repository URL.
4. Select the required version, branch, or commit.
5. Add the `Pager` package product to your app target.

Minimum supported iOS version: 15.6.

If this fork does not yet have a release tag, add it by branch or commit until you create your first SwiftPM release tag.

## Usage

Import the package module and subclass `PagerController` (a `UIViewController` subclass), then provide pager data either by calling a setup helper or by implementing the data source methods.

```swift
import Pager

final class TabsViewController: PagerController {
    override func viewDidLoad() {
        super.viewDidLoad()
        dataSource = self
    }
}
```

## Data Source

```swift
func numberOfTabs(_ pager: PagerController) -> Int
func tabViewForIndex(_ index: Int, pager: PagerController) -> UIView
optional func viewForTabAtIndex(_ index: Int, pager: PagerController) -> UIView
optional func controllerForTabAtIndex(_ index: Int, pager: PagerController) -> UIViewController
```

## Delegate

```swift
optional func didChangeTabToIndex(_ pager: PagerController, index: Int)
optional func didChangeTabToIndex(_ pager: PagerController, index: Int, previousIndex: Int)
optional func didChangeTabToIndex(_ pager: PagerController, index: Int, previousIndex: Int, swipe: Bool)
```

## Resources

The package currently contains Swift source only. There are no package resources to process and no resource bundle lookup is required.

## Release Notes

### SwiftPM-only migration

- Removed CocoaPods support and the legacy Xcode sample project.
- Added root `Package.swift` with a `Pager` library product.
- Moved library sources into `Sources/Pager/` for native SwiftPM layout.
- Declared SwiftPM platform support as `.iOS(.v15)` while documenting iOS 15.6 as the intended minimum supported runtime.

## Contact

- [Lucas Farah](mailto:lucas.farah@me.com) - [@7farah7](http://twitter.com/7farah7)
- [Lucas Martins](mailto:lucoceano@gmail.com) - [lucoceano.com](http://www.lucoceano.com)

Pager is a port from [CKViewPager](https://github.com/lucoceano/CKViewPager) to Swift.

## License

Pager is MIT licensed. See the LICENSE file for more info.
