### iOS에서 하단 탭바 구현하기   
- ```UITabbarController``` 를 이용함
- ```UITabbarController``` 은 여러 뷰컨트롤러들을 세팅할수 있음
    - ```setViewControllers()``` 메소드를 이용해서 코드로 설정가능
    - `viewControllers` 프로퍼티로 확인 가능
- `selectedIndex` 를 통해서 어떤 뷰컨트롤러를 선택되었는지 확인가능
- 각 Tab Bar Item 는 `UITabBarItem`으로 구성됨
    - 각 뷰컨트롤러에서 `image`, `title` 프로퍼티 설정해줌

### 탭바 컨트롤러의 주요 view   
![image](https://user-images.githubusercontent.com/109661308/182400940-b6f9af3a-079f-489a-9833-e14cb531eb3f.png)
