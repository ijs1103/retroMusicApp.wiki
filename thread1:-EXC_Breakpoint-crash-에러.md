

`DispatchSourceTimer`의 해제 코드를 작성하였는데, `timer = nil` 코드가 에러를 발생시켰다.

`timer.cancel()`만 해줘도 메모리에서 해제가 된다고 한다.

또한, 타이머가 suspended 상태일 경우 `timer.resume()` 다시 재개하고 `timer.cancel()`을 해야한다.

결론적으로 timer 해제 코드를 아래와 같이 작성하였다.

```

if timerStatus == .suspended {
   timer?.resume()
}
timer?.cancel()

```