# ios-actions-demo

Minimal SwiftUI app built on GitHub Actions `macos-latest` with `xcodebuild` for the iOS Simulator (no code signing).

## Workflow

`.github/workflows/ios-build.yml` runs on push to `main` and on pull requests:

```bash
xcodebuild \
  -project IOSActionsDemo.xcodeproj \
  -scheme IOSActionsDemo \
  -configuration Debug \
  -sdk iphonesimulator \
  -destination 'generic/platform=iOS Simulator' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

## Files

- `IOSActionsDemo.xcodeproj` — minimal Xcode project (shared scheme included)
- `IOSActionsDemo/` — SwiftUI sources
