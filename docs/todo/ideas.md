# Ideas

- **Detect `swift test`**: Let `ProcessInfo.isTest` recognize a test run started with `swift test`. It looks for `XCTestConfigurationFilePath`, which only Xcode sets, so `snap-dependencies` rejects the overrides of its tests and they crash. In a test run with `swift test`, the class `XCTestCase` is loaded, which could serve as the check.
