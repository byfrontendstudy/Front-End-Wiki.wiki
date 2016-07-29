# RequestAnimationFrame

기존에 JavaScript로 Animation을 구현할때는 setInterval을 이용하여 구현하였다.
일정 주기마다 CSS값을 바꿔서 움직이는 식이였는데 이는 비효율적인 측면을 가지고 있다.

## setInterval을 이용한 애니메이션이 비효율적인 이유
일반적으로 모든 Display 기기는 주파수를 가진다.

여기서 말하는 주파수란 화면이 얼마나 깜빡거리는지를 말한다.

일반적인 LCD모니터는 1초에 60번 깜빡거린다.

그런데 모니터 주파수를 JavaScript의 API로는 체크할 수가 없다.

그렇다보니 일반적으로 1000 / 60(1000ms의 60, 고로 60tps)로 잡고 하는데 이보다 주파수가 낮거나 높다면 1tps