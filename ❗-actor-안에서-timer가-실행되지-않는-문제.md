- actor로 작성된 AudioHelper 내에서 amplitude를 뽑아내기 위해 타이머를 이용해 0.08초마다 함수를 실행시켜야 함
- 내부에서 타이머를 작성하고 실행시키면 아무 동작도 하지 않는 문제 발견

```swift
    private func setTimer() {
        timer = Timer.scheduledTimer(timeInterval: 0.08, repeats: true) { [weak self] _ in
            Task {
                print("calculate amplitude")
                await self?.calculateRecorderAmplitude()
            }
        }
    }
```

[[Performing a delayed and/or repeating operation in a Swift Actor – Wade Tregaskis](https://wadetregaskis.com/performing-a-delayed-and-or-repeating-operation-in-a-swift-actor/)](https://wadetregaskis.com/performing-a-delayed-and-or-repeating-operation-in-a-swift-actor/)

> Timer relies on [`[RunLoop](https://developer.apple.com/documentation/foundation/runloop/)`](https://developer.apple.com/documentation/foundation/runloop/) (`NSRunLoop`) to actually schedule itself and be executed. `RunLoop`s are *normally* created automatically in most cases and kind of just work magically in the background.
타이머는 `RunLoop` 에 의존하여 실제로 자신을 예약하고 실행됩니다. `RunLoop` 는 일반적으로 대부분의 경우 자동으로 생성되며 백그라운드에서 마술처럼 작동합니다.
> 

> Actors don’t have runloops. More accurately – the magical, mutually-exclusive context in which an actor runs is not a `RunLoop` and does not interact with `RunLoop`s. Actors use a relatively new [`[Executor](https://developer.apple.com/documentation/swift/executor/)`](https://developer.apple.com/documentation/swift/executor/) class family, but at least for now (2022) those are basically useless – literally the only method they have is to add a task to be executed as soon as possible. They provide no way to schedule a task after a delay.
액터에는 런루프가 없습니다. 더 정확하게 말하자면, 액터의 상호 배타적인 context는 `RunLoop` 가 아니며, `RunLoop`와 상호작용하지 않습니다. 액터는 비교적 새로운 Executor 클래스 패밀리를 사용하지만, 적어도 지금(2022년)에는 기본적으로 쓸모가 없습니다 - 말 그대로 그들이 가진 유일한 방법은 가능한 한 빨리 실행되는 Task를 추가하는 것입니다. 지금은 일정 시간 후 작업을 예약할 수 있는 방법을 제공하지 않습니다.
> 

액터는 런루프가 없으므로 여기서 타이머를 초기화한다 하더라도 실행시키는 주체가 없어 실행되지 않는 것으로 추정됩니다. 진폭을 계산해서 UI에 보여주는 작업을 타이머를 통해 해야 하므로 메인 런루프에 추가해 주었습니다.

```swift
    private func setTimer() {
        timer = Timer(timeInterval: 0.08, repeats: true) { [weak self] _ in
            Task {
                print("calculate amplitude")
                await self?.calculateRecorderAmplitude()
            }
        }
        ㄷRunLoop.main.add(timer!, forMode: .common)
    }
```