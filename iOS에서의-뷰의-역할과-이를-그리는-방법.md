### iOS 앱에서 View의 역할   
* 앱에서 가지고 있는 데이터를 사용자에게 보여줌   
* 사용자의 인터랙션을 받아서 앱에 알려주는 역할 (Web에서의 Front-end 개념)   

### iOS 앱에서 View를 그리는 방법   
#### UI의 역사   
![image](https://user-images.githubusercontent.com/109661308/181296976-23c2ccb3-c658-4028-91be-e90e4fe9aa19.png)   

#### UIKit (Storyboard)   
* Pros   
    + view를 위한 코드를 적게 작성할 수 있다.   
    + view를 직관적으로 이해하기 쉽다.   
    + view의 작업 속도가 빠르다   
* Cons   
    + 작업 내용을 보기가 어렵다 -> 컨플릭트 발생시 xml을 보고 수정해야함.   
    + 재사용성이 낮다   
    + view의 동적 변화에 제약   

#### UIKit (Code)   
* Pros   
    + 작업 내용을 보기가 쉽다   
    + 재사용성이 높다   
    + 동적 변화에 제약이 적다   
* Cons   
    + View를 위한 코드가 많이 필요함   
    + View를 직관적으로 이해하기 어려움   
    + 작업의 속도가 느림   

### SwiftUI   
* Pros   
    + 작업 내용을 보기가 쉽다   
    + 재사용성이 높다   
    + view를 위한 코드를 적게 작성할 수 있다   
    + view를 직관적으로 이해하기 쉽다   
    + 작업 속도가 빠름   
* Cons   
    + 현재 대부분의 프로젝트는 UIKit 기반이 많음(SwiftUI의 개쩌는 장점에도 불구하고 UIKit을 공부해야 하는 이유)   
    + iOS 버전에 따라 분기를 태워서 버전별로 관리해줘야함