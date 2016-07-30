# RequestAnimationFrame

기존에 JavaScript로 Animation을 구현할때는 setInterval을 이용하여 구현하였다.
일정 주기마다 CSS값을 바꿔서 움직이는 식이였는데 이는 비효율적인 측면을 가지고 있다.

## setInterval을 이용한 애니메이션이 비효율적인 이유
일반적으로 모든 Display 기기는 주파수를 가진다.

여기서 말하는 주파수란 화면이 얼마나 깜빡거리는지를 말한다.

일반적인 LCD모니터는 1초에 60번 깜빡거린다.

그런데 모니터 주파수를 JavaScript의 API로는 체크할 수가 없다.

그렇다보니 일반적으로 1000 / 60(1000ms의 60, 고로 60tps)로 잡고 하는데 이보다 주파수가 낮거나 높다면 1tps씩 오차 범위가 발생하게 된다. 이는 곧 프레임 저하로 이어지는데, 그 때문에 하드웨어는 불필요한 성능 낭비를 하게되고 애니메이션이 살짝 끊켜보이는 결과를 초래한다.

## RequestAnimationFrame

새로운 기술 혹은 스팩들은 항상 어떠한 문제를 해결하기위해 나온다.

그래서 무언가 새로운게 나오면 그것이 어떤 문제를 해결하기위해서 나왔는가를 알아야하는데,

RequestAnimationFrame는 setInterval로 애니메이션을 만들었을때 발생했던 문제들을 해결하기위해서 나왔다.

RequestAnimationFrame는 모니터 주파수에 맞춰서 자동으로 애니메이션을 구현시켜준다.

그 때문에 setInterval에서 interval을 설정한 것과 다르게 RequestAnimationFrame은 인자로 콜백함수 하나만 받는다.

그리고 인터벌은 모니터의 주파수에 맞춰서 자동으로 실행된다.

그럼 setInterval과 RequestAnimationFrame으로 작성한 코드를 비교해보자.

어떤가 ? 차이점이 거의 없다.

이미 setInterval을 이용해 작성한 애니메이션을 RequestAnimationFrame으로 전환하는건 아주 쉽다.

CanIuse를 보면 지원율이 나쁘지 않은 편이지만 android 하위 브라우저의 지원율은 낮은 편이다.

하지면 폴리필도 쉽게 만들 수 있기 때문에 지원되는 브라우저의 경우는 RequestAnimationFrame을 사용하는것을 권고한다.
