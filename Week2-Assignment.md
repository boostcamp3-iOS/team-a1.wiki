## 🤔 개인 과제

#### 1. 생각하고 적어보기 - 나는 프로그래머인데 왜 H.I.G를 배울까?

> 성준
* 개발자들과 디자이너들 사이에서 통용되는 공식 용어를 알고 사용할 수 있습니다.
  - 이는 협업 간 커뮤니케이션에 큰 도움을 줄 수 있습니다.

* 일련의 작업들이 어떠한 방식으로 동작하는 지 이해 할 수 있습니다.
  - 앱이나 화면을 설계할 때 큰 도움을 줄 수 있습니다.

* Apple에서 정의한 Guideline을 통해 사용자의 관점에서 이해 할 수 있도록 도와줍니다.
  - 사용자가 직접 터치하고 반응하는 화면을 구현하는 개발자로써 좀 더 사용 친화적인 결과물을 내놓을 수 있도록 도움을 줄 수 있습니다.

> 혜리
* 좋은 인터페이스를 제공합니다.

* 일관적인 애플리케이션을 제공합니다.
  - 내가 만드는 애플리케이션은 결국 사용자가 사용하는 것이기 때문에 일관적인 아이콘이나 액션들을 제공합니다.

#### 2. UIButton 클래스를 흉내낸 나의 버튼 클래스 만들어보기

* UIButton이나 UIControl이 아닌 UIView를 상속받아 만들어 봅니다.
* 어렵다면 모둠원과 협심하여 하나의 저장소에서 구현해봐도 좋습니다.


## 🙌 모둠 과제

#### 1. MVC/MVVM/MVP 디자인 패턴

> 정의
* MVC
  - aaaa
* MVVM
  > Model-View-ViewModel으로 구성
    - Model : 데이터처리, 비지니스 논리, 서비스 클라이언트 등으로 구성됩니다.
    - View : 사용자의 눈에 보이는 인터페이스, 레이아웃
    - ViewModel : View와는 Command, Data Binding로 연결하고 model과는 데이터를 주고 받습니다.
  - 특징:
    - MVVM패턴은 Command패턴과 Data Binding패턴을 사용한다. 이 패턴으로 View와 ViewModel은 의존성이 사라집니다.
    - ViewModel과 View는 1:N 관계
  - 장단점:
    - 장점
      - View와 ViewModel은 의존성을 없애 각각의 부분은 독립적이기 때문에 모듈화하여 개발할 수 있습니다.
    - 단점
      - ViewModel의 설계가 어렵습니다.
  - 참고자료 : 
    - [[MVVM 참고자료 1](https://en.wikipedia.org/wiki/Model–view–viewmodel)]
    - [[MVVM 참고자료 2](https://justhackem.wordpress.com/2017/03/05/mvvm-architectural-pattern)]

* MVP
  - cccc

> 프로젝트 설계에서 디자인 패턴이 왜 필요할까?

#### 2. Cocoa Touch Framework는 어떤 디자인 패턴일까?