특정 VC에서만 navigationBar를 보이기 위하여 viewWillAppear에서 `navigationController?.setNavigationBarHidden(false, animated: animated)`을 하였으나 

의도한대로 동작이 되지 않음.

스택오버플로우에서 검색한 결과, 아래와 같이 viewWillDisappear에도 코드를 추가하니 해결됨.

```swift
    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        navigationController?.setNavigationBarHidden(false, animated: animated)
    }
    
    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)
        DispatchQueue.main.async {
            self.navigationController?.setNavigationBarHidden(true, animated: animated)
        }
    }
```