
SearchBar의 텍스트 색상 및 배경 색상이 변경되지 않았다. AppDelegate에서 다음과 같은 코드를 추가하니 변경할 수 있었다.

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // SearchTextField의 bg 및 textColor를 변경
        UITextField.appearance(whenContainedInInstancesOf: [UISearchBar.self]).defaultTextAttributes = [NSAttributedString.Key.foregroundColor: UIColor.white]
        return true
    }

```