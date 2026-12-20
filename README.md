# awesome-ios

Curated iOS packages, selection notes and a practical evaluation exercise.

**Developer preview · MIT**

## Selection guide

| Dependency | Use case | Installation starting point |
|---|---|---|
| [Alamofire/Alamofire](https://github.com/Alamofire/Alamofire) | Compose requests and retries | `Xcode → Add Package Dependencies → https://github.com/Alamofire/Alamofire` |
| [onevcat/Kingfisher](https://github.com/onevcat/Kingfisher) | Cache remote images | `Xcode → Add Package Dependencies → https://github.com/onevcat/Kingfisher` |
| [SnapKit/SnapKit](https://github.com/SnapKit/SnapKit) | Express UIKit constraints | `Xcode → Add Package Dependencies → https://github.com/SnapKit/SnapKit` |
| [groue/GRDB.swift](https://github.com/groue/GRDB.swift) | Run SQLite migrations | `Xcode → Add Package Dependencies → https://github.com/groue/GRDB.swift` |
| [pointfreeco/swift-composable-architecture](https://github.com/pointfreeco/swift-composable-architecture) | Test reducer effects | `Xcode → Add Package Dependencies → https://github.com/pointfreeco/swift-composable-architecture` |
| [airbnb/lottie-ios](https://github.com/airbnb/lottie-ios) | Render motion assets | `Xcode → Add Package Dependencies → https://github.com/airbnb/lottie-ios` |

## Evaluation exercise

Scroll through a photo feed twice. Measure network requests after warming the cache and compare against URLSession alone.

The [machine-readable list](packages.json) is a shortlist. Check the upstream release, license, platform support and setup steps before adopting. Replace version markers with a compatible release. The offline check validates structure only.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
