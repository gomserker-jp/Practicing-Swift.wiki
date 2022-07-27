### 기존의 앱 라이프 사이클
<img width="375" alt="image" src="https://user-images.githubusercontent.com/109661308/181291491-847d8124-146e-438f-bd93-83f18b31ea3e.png">
   
크게 'Process Lifecycle'과 'UI Lifecycle'로 나누어져있다.   

<img width="375" alt="image" src="https://user-images.githubusercontent.com/109661308/181292000-d75e8174-5d42-4a35-96b8-6b32d133478d.png">

### iOS 13 부터의 변화   
<img width="375" alt="image" src="https://user-images.githubusercontent.com/109661308/181292298-59ab45b9-64cd-4e59-a13c-2248fa2a9465.png">   

iOS 13 부터는 멀티 윈도우(앱 하나에서 2개 이상의 뷰를 제공)를 제공해주면서 Process Lifecycle, UI Lifecycle 책임에 변화가 필요해지고, 각 담당자가 변경된다. 이 전까지는 App delegate가 UI Lifecycle 까지 담당했다면 iOS 13부터는 UI Lifecycle은 Scene Delegate가 담당하게 된다. 또한, Scene의 상태는 다음과 같이 변경된다.   
<img width="375" alt="image" src="https://user-images.githubusercontent.com/109661308/181292909-6f954c9e-6bac-4cbc-ac7e-8413898aa68e.png">   

### 개발자의 Responsibility   
* 앱이 fore-ground에 들어갈 때   
Initial UI 준비 - 앱이 실행될 때의 초기 UI를 준비   
User와의 상호작용 준비 - 앱이 실행됐을 때의 상호작용을 준비   
* fore-ground를 떠날때   
데이터 저장   
앱의 작업을 최소화할 준비 - 앱이 관심을 못 받고 있는데 계속 돌아가고 있으면 시스템이 해당 앱을 종료함   
* background에 들어갈때   
앱의 작업을 중단   
메모리 비우기   
현재 상태를 저장하고 다음을 준비 - 현재 상태 그대로 다시 실행될 수 있도록   

덧) 22.07.28 현재 delegate란 것에 대한 이해가 아직 부족하다. 공부하고 이 파트를 다시 볼것.