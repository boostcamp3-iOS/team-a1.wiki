## 🤔 개인 과제

#### 1. 생각하고 적어보기 - 나는 프로그래머인데 왜 H.I.G를 배울까?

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