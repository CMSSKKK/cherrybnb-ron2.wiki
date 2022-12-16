<details>
<summary> 
<h1>1. Xcode 프로젝트 파일을 `Tuist`로 바꾸기</h1>
</summary>

### 📍 했던 의사결정
- gitignore 에 실행파일을 넣도록 함(.xcodeproj .xcworkspace) 
- 프로젝트 생성 전 필요한 기본 설정에 대해 논의하고 설정파일에 셋팅. 
- 머지/리베이스 후 `tuist generate` 명령어로 프로젝트 파일 재생성 
<img width="792" alt="스크린샷 2022-05-27 오후 2 26 00" src="https://user-images.githubusercontent.com/59790540/170635208-c37dabde-6a4f-458b-8161-e2d899b6ae90.png">



### 📍 결정을 한 이유
- PR 머지 시 실행 파일 conflict가 나는 과정이 번거로움. 
- 프로젝트 관리 툴 중 tuist까 프로젝트 설정을 swift 파일로 관리할 수 있는 장점이 있음. 
- 머지 컨플릭을 해결하는 과정을 아는 것도 중요하지만 프로젝트 관리 도구를 써보는 것도 좋은 경험이라 생각. 

### 📍 결과 & 배운 점

- tuist 꼭 써야할까..? 
    - 실행파일을 올리지 않으니 컨플릭트가 안나서 편리.
    - Project, Target 파일에 대한 학습을 할 수 있었다. 
    - 사용할 외부 라이브러리를 올리고, 셋팅하는데 시행착오가 많이 발생.  
    - 많은 인원이 협업하는 상황에서 tuist와 같은 프로젝트 관리 툴을 고려해보는게 좋을 것 같다. 

</details>

<details>
<summary> 
<h1>2. Quick과 Nimble을 사용한 테스트</h1>
</summary>
### 📍 했던 의사결정
- 기능 개발 전, 사용자 입장에서의 기능과, 기능에 필요한 세부 예시들을 정의한다. 
- Given-When-Then이라는 시나리오 형태의 예시를 기술적인 언어가 아닌 평범한 말(ubiquitous language)로 서술해서 작성한다. 
- 예시 시나리오를 기준으로 '무엇을 테스트할 것인지' 결정하고 테스트 케이스로 사용한다.
- BDD 방식의 Testing을 지원하는 Quick과 Nimble 프레임워크를 사용한다.

(작성한 예시들)
![Screen Shot 2022-05-27 at 12 08 00 PM](https://user-images.githubusercontent.com/17468015/170621250-84493d11-8fed-479e-b3e6-711851f2725b.png)


### 📍 결정을 한 이유
- 단위 테스트를 더 효과적으로 하고 싶었다.
- '무엇을 테스트해야할지'에 대해 고민하던 중 [Behavior-driven development](https://bumgeunsong.notion.site/BDD-BDD-7cd17c11cf214cbd8dde79e42929452)의 개념을 알게 됐다.
- BDD는 단순 테스트보다 더 큰 개념이지만, 일단 이번 프로젝트에서는 Testing 부분에 초점을 맞춰 적용해보기로 했다. 
- '특정 객체의 이런 함수가 이런 return값이 나오는지 테스트해야한다'는 관점보다, '사용자가 원하는 것을 충족시키기 위한 테스트'라는 관점이 더 직관적이고 효과적이다.

![bdt](https://user-images.githubusercontent.com/17468015/170620193-8ba374c1-ba5a-4ed1-823b-9201c5fda631.png)


- XCTest 프레임워크의 문법은 절차적인 관점으로 구조화돼있어서, 이번 프로젝트에는 Quick/Nimble을 도입하기로 결정했다. (자세한 내용은 [여기](https://bumgeunsong.notion.site/XCTest-Quick-Nimble-Behavior-driven-Testing-cfc7a9e5e3f64a1db56fd3060da8f935))
- Quick은 테스트케이스를 Given-when-then으로 구조화할 수 있으며, 디스크립션 덕분에 가독성이 매우 좋다. 

```swift
class BoardSpec: QuickSpec {
    override func spec() {
        var board: Board!
        beforeEach {
            board = Board()
        }
        
        describe("사용자(X) 차례일 때") {
            context("한 칸 움직이면") {
                it("상대방(O) 차례로 넘어간다") {
                    try! board.playRandom()
                    expect(board.state).to(equal(.playing(.nought)))
                }
            }
        }
    }
}
```

- 실패 메시지도 훨씬 더 직관적이다.

![failuremessage](https://user-images.githubusercontent.com/17468015/170620085-9fc63b16-8c83-4d86-8f05-df2ec55c35ab.png)

![fail](https://user-images.githubusercontent.com/17468015/170620236-84af2a1a-522d-4408-8ca4-2fbb0aa2613b.png)



### 📍 결과 & 배운 점
- ViewController-View가 포함된 예시는 여전히 테스트하기가 어려웠다.
  - 작성한 예시는 어떤 상황에서의 행동과 결과를 나타낼 뿐, 어떤 객체를 테스트해야하는지는 말해주지 않는다.
  - 대부분의 사용자 행동과 결과는 View-VC를 거쳐서 나타나게 되는데, View-ViewController의 경우는 상태를 테스트하기가 어렵다.
  - 따라서 예시 케이스와 테스트를 완전히 1:1로 매치하는 게 어려웠다.
    - '아무것도 입력하지 않은 상태에서 - 검색바를 터치하면 - 검색 바의 텍스트 필드로 포커스가 이동한다.' 
    - '검색 창에 단어를 입력한 상태에서 - 단어를 지우면 - 지워진 단어와 일치하는 목적지 리스트가 보여진다.'
    - 등등.

</details>

<details>
<summary> 
<h1>3. ViewController 역할 분해하기</h1>
</summary>
(Chez)

### 📍 했던 의사결정

- CollectionView 의 Delegate와 DataSource를 ViewController에서 분리 하자 

### 📍 결과 & 배운 점


<img width="954" alt="스크린샷 2022-06-03 오후 2 06 53" src="https://user-images.githubusercontent.com/59790540/171805410-870cb61d-034d-493c-8d99-a6bfe5c5f0e2.png">


### 📍 결정을 한 이유

```swift
func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        if isSearching {
            return searchResultData.count
        }
        return recommendationData.count
    }
```
</details>

<details>
<summary> 
<h1>4. Calendar Picker 모듈 설계 & 구현하기</h1>
</summary>
(Eddy)

### 📍 했던 의사결정

![Screen Shot 2022-06-03 at 2 21 05 PM](https://user-images.githubusercontent.com/17468015/171791466-7561a258-c623-4ebc-bf1c-8c59214bc640.png)

- 월을 나타내는 Month 구조체를 만들고 콜렉션 뷰의 섹션에 채울 데이터를 담당하게 함.
- 날짜를 나타내는 Day 구조체를 만들고, 콜렉션 뷰의 아이템에 채울 데이터를 담당하게 함.
- CalendarPicker Model은 Foundation의 Calendar를 사용해 주어진 기준일로부터 N개의 Month와 Day를 생성.

- Controller는 Model과 View를 직접적으로 알고 있도록 함.
- Model과 View는 Controller를 알지 못하므로, 각각 Closure와 Delegate로 Controller와 소통하도록 함.


### 📍 결과 & 배운 점

### ✍️ 캘린더의 각종 예외 처리
  - Foundation에는 Calendar 객체가 있다.
  - Calendar는 상당히 예상치 못한 행동이나 엣지 케이스가 많이 존재한다.
  - 뭔가 다 적기엔 자잘자잘한데 그것들을 찾아내는데 오래걸렸다.
  - Date라는 게 UTC 기준이고, 그냥 Print 했을 때는 현재 시간대의 시점과 맞지 않는다는 점도 헷갈렸다. (Formatting을 해야한다.)

### ✍️ 생성 로직의 배치에 대해
  - Month와 Day를 '생성'하는 로직이 복잡했다. 기준일에 따라서 채워야하는 날짜와 첫날의 요일 등이 달라지기 때문. 
  - 이 부분을 처음에는 상위 모듈 (`CalendarPicker`)에서 다 가지고 있었다. 그러자 클라이언트 객체에서 너무 많은 인자를 알아야 했다. 
  - Day, Month의 생성자 안으로 옮겨서 배치했다. 현재는 Day, Month의 생성 로직이 딱 한가지 경우만 있기 때문에 생성자에 복잡한 로직이 들어가도 문제는 되지 않았다. 
  - 하지만 곰곰이 생각해보니 나중에 Month와 Day를 생성하는 로직이 바뀐다면, (예를 들어 기준일의 달 전체를 보여주는 게 아니라, 기준일이 속한 '주'부터 보여준다면? 기준일이 속한 '날짜'부터 보여준다면?) 그때마다 생성자를 추가하거나 클라이언트를 변경해야한다는 것을 깨달았다.
  - 이럴 때는 생성 로직만 담당하는 별도의 Factory를 만들어, '사용하는 객체'와 '사용되는 객체' 둘다 생성 로직을 최소한으로 알도록 변경해야 한다는 점을 배웠다.

### ✍️ 구조체의 설계
  - Bool 프로퍼티에 옵셔널을 쓴다면..?
    - Day에는 date, isSelected, isPast 등의 속성이 있다. 이걸 바탕으로 Cell에서 View를 설정한다.
    - 하지만 캘린더에서는 요일을 맞추기 위해서 '지난 달의 날짜'를 비어있는 셀로 표현해야 한다.
    - 이 경우 empty Day이니까 nil을 넣을 수 있게 프로퍼티를 옵셔널로 바꿨다.
    - 하지만 리뷰를 받으면서 배운 것은 날짜를 나타내는 구조체인데 Date에 옵셔널을 쓴다면 굉장히 헷갈릴 수 있다는 점.
    - `isWithInLastMonth`로 수정했다. 그리고 이 프로퍼티에 따라 Cell에서 Empty View를 보여주록 바꾸었다.

### ✍️ Delegate VS Closure
  - CalendarPicker 모델 객체가 선택된 날짜를 다른 객체에게 보내줘야 함.
  - 이때 Delegate를 쓸 것인가, Closure를 쓸것인가 고민하다가 Closure를 씀.
  - Delegate와 Closure는 객체간 1:1 커뮤니케이션을 가능하게 함.
  - Delegate는 두 객체간 커뮤니케이션이 다양할때 protocol로 묶어서 한번에 정의할 수 있고, 좀 더 위임받는 '수신 객체'를 드러내줌. 다만 써야할 코드가 많아 복잡함.
  - Closure는 훨씬 더 문법이 간단하고, 커뮤니케이션이 1-2개 수준일 때 편리함. 
  - 모델의 경우는 커뮤니케이션이 상황이 1개뿐이었기 때문에 간단하게 클로져로 구현함.

![selection_range_demo](https://user-images.githubusercontent.com/17468015/171791496-42773309-83f0-4ffd-9746-c4d9bb6f93ce.gif)

### ✍️ 배열과 동시에 해시테이블 사용하기
  - 모델은 특정 Date가 Month의 몇번째 index, Day의 몇번째 index에 있는지 찾는 연산이 많이 필요하다.
  - 특정한 Day가 선택되었을 때 가지고 있는 구조체들의 상태를 변경해줘야 하기 때문이다.
  - 이 연산을 효율화하기 위해서 단순 배열 형태가 아닌, Date로 빠르게 인덱스를 찾을 수 있도록 Dictionary를 구현

```swift
var datePositions = [Date: (Int, Int)]()

private func getDatePositions(months: [Month]) -> [Date: (Int, Int)] {
    var datePosition = [Date: (Int, Int)]()

    for m in 0..<months.count {
        for d in months[m].firstDayWeekday-1..<months[m].days.count {
            datePosition[months[m].days[d].date] = (m, d)
        }
    }
    return datePosition
}
```


### ✍️ 함수 인자를 사용한 중복 제거
  - 선택 날짜 사이에 존재하는 모든 날짜의 상태를 바꿔줘야 함.
  - 만약 선택 날짜가 서로 다른 월에 존재한다면 상태를 바꿀 날짜를 찾는 로직이 서로 다르기 때문에, 케이스마다 중복이 많이 발생했음.
  - 상태를 바꿀 날짜를 찾는 로직 (클로저)를 인자로 받는 함수를 구현

```swift
private mutating func toggleBetweenSelection(monthsIndex: Int, where shouldToggle: (Int) -> Bool) {
    let newDays: [Day] = months[monthsIndex].days.enumerated().map { (i, day) in
        var day = day
        if shouldToggle(i) { day.isBetweenSelection.toggle() }
        return day
    }
    months[monthsIndex].days = newDays
}
```

- 다음과 같이 사용
```swift
if beginningMonth == endingMonth {
    // 시작과 끝의 먼스가 같다면 시작 날짜부터 끝 날짜까지 바꿔준다.
    toggleBetweenSelection(monthsIndex: beginningMonth) { beginngDay < $0 && $0 < endingDay }
} else {
    // 시작과 끝의 월이 다르다면, 다음에 대해 isBetweenSelection을 바꿔준다.

    // 1) 시작 날짜부터 시작 월의 끝
    toggleBetweenSelection(monthsIndex: beginningMonth) { $0 > beginngDay }

    // 2) 시작 월과 끝 월 사이의 월 모두
    (beginningMonth+1..<endingMonth).forEach { monthIndex in
        toggleBetweenSelection(monthsIndex: monthIndex, where: { _ in true })
    }

    // 3) 마지막 월의 시작부터 마지막 날짜
    toggleBetweenSelection(monthsIndex: endingMonth) { $0 < endingDay }
}
```
</details>


<details>
<summary><h1>5. ViewController 다시 리팩토링</h1>
</summary>

### 📍 했던 의사결정
- 기존의 위치 검색을 담당하는 Location Search View Controller와 하위 DataSource/Delegate의 구조를 리팩토링하기로 결정.
- 하위 컨트롤러에서 Navigation을 직접 알지 못하도록 하고, 화면 전환 및 Search bar 로직을 상위 컨트롤러로 위임
- DataSource 객체와 Delegate 객체를 병합
- 하위 컨트롤러와 상위 컨트롤러의 소통을 클로저에서 델리게이트로 변경.

### 📍 했던 의사결정의 근거

- 리팩토링을 하기로 결정한 이유
  - 의존성 역전(IoC)와 의존성 주입(DI)을 사용하여 결합도를 낮추는 것이 이번주의 목표였음. 
  - 위치 검색을 담당하는 Location Search View Controller의 역할이 너무 많아서 하위 객체로 분리하려고 지난주에 시도했던 결과였음. (3번)
  - 하지만 분리 후에 추가된 화면 로직이 있었고, 이를 처리하는 방식이 전체 실행 흐름을 이해하기 어렵게 만들고 있었음. 
  - 어디서부터 결합도를 낮춰야할지 혼란스러웠음. (분명 같이 리팩토링한 코드인데도)
  - 일단 의존성을 역전하는 것보다, 객체 간의 역할 분리를 다시하는 것이 먼저라고 판단함.

(😵‍💫 Before) 
![Screen Shot 2022-06-10 at 3 30 19 PM](https://user-images.githubusercontent.com/17468015/173004810-5c99ae45-9158-4fd7-ad26-fd0e52f41fd8.png)


### 📍 결과 & 배운 점

### 첫번째 변경: 네비게이션 관련 로직을 상위 컨트롤러로 위임.
  - 기존 코드에서는 Delegate가 화면 전환 및 데이터 소스 접근을 위해 NavigationController와 CollectionView에 의존하고 있었음

```swift
// SearchLocationViewController.swift
self.recommendationDelegate = RecommandationDelegate(
                                navigation: self.navigationController ?? UINavigationController(), 
                                collectionView: self.collectionView)
```

```swift
// RecommandationDelegate.swift
func collectionView(_ collectionView: UICollectionView, didSelectItemAt indexPath: IndexPath) {
        let searchDateVC = SearchDateViewController()

        guard let datasource = self.collectionView?.dataSource as? RecommendationDataSource else { return }

        let place = datasource.recommendationData[indexPath.item]
        searchDateVC.queryParameter.place = place
        self.navigationController?.pushViewController(searchDateVC, animated: true)
    }
```
- 하지만 Navigation 관련 로직은 '상위 컨트롤러'가 처리하는 게 맞다고 판단하여 모두 상위로 위임하도록 변경
- 하위 컨트롤러인 `LocationSearchRecommendationController`가 상위 컨트롤러인 LocationSearchViewController에게 delegate로 네비게이션 처리를 위임.

```swift
extension LocationSearchViewController: LocationSearchRecommendationControllerDelegate {
    func didLoadData() {
        DispatchQueue.main.async {
            self.collectionView.reloadData()
        }
    }
    
    func didSelectPlace(_ place: Place) {
        moveToNextVC(with: place)
    }

    func didFindMultipleLocation(_ mapItems: [MKMapItem]) {
        switchToDetail(data: mapItems)
        return
    }
}
```

```swift
// 하위 컨트롤러 메서드 중 일부
// 추천한 장소를 사용자가 탭했을 때
extension LocationSearchRecommendationController: UICollectionViewDelegate {
    func collectionView(_ collectionView: UICollectionView, didSelectItemAt indexPath: IndexPath) {
        let place = recommendationData[indexPath.item]
        self.delegate?.didSelectPlace(place) // 위임!
    }
}
```



### 두번째 변경: DataSource 객체와 Delegate 객체를 병합
  - Delegate를 DataSource와 따로 분리하면, 대부분의 행동을 하기 위해서 DataSource의 데이터 변수를 참조해야하는 상황이 발생함.
  - 이런 경우에는 Delegate & DataSource를 아예 합치는 게 불필요한 복잡성을 줄이는 방법이라는 (글을 읽음)[https://www.hackingwithswift.com/articles/86/how-to-move-data-sources-and-delegates-out-of-your-view-controllers].
```swift

// RecommandationDelegate.swift
func collectionView(_ collectionView: UICollectionView, didSelectItemAt indexPath: IndexPath) {
        let searchDateVC = SearchDateViewController()

        guard let datasource = self.collectionView?.dataSource as? RecommendationDataSource else { return } // 이 부분 ⚠️ 
        let place = datasource.recommendationData[indexPath.item]**

        searchDateVC.queryParameter.place = place
        self.navigationController?.pushViewController(searchDateVC, animated: true)
    }
```
  - 둘을 합친 객체를 만들고 이름은 Controller로 변경. 
  - 꼭 View Controller만 Controller라는 법은 없음. View Controller의 일을 나눠갖는 DataSource + Delegate도 (하위) 컨트롤러다.


### 3번째 변경: 하위 컨트롤러와 상위 컨트롤러의 소통을 클로저에서 델리게이트로 변경.
  - Closure는 1-2개의 간단한 작업을 넘길 땐 편리하다.
  - 하지만 서로 소통하는 방식이 다양하고 그에 따른 처리도 다양할 때는, Delegate로 정돈하는 것이 읽기 좋다. (물론 Delegate도 단점이 있지만)

```swift
protocol LocationSearchRecommendationControllerDelegate: AnyObject {
    func didLoadData()
    func didSelectPlace(_ place: Place)
}
```

```swift
class LocationSearchRecommendationController: NSObject, UICollectionViewDataSource {

    private(set) var recommendationData = [Place]()

    weak var delegate: LocationSearchRecommendationControllerDelegate?
    
    func getRecommendation() {
        let location = Location.makeRandomInKR()
        let recommendSuccessStubRequest = DefaultRecommendator(httpService: ResponseSuccessStub())

        recommendSuccessStubRequest.recommend(for: location) { [weak self] place in
            guard let self = self, let place = place else { return }
            self.recommendationData = place
            self.delegate?.didLoadData() // 데이터를 불러오고 나면 Delegate 함수 호출
        }
    }
    // ...
}
```

(After 👍 )
![Screen Shot 2022-06-10 at 4 10 26 PM](https://user-images.githubusercontent.com/17468015/173010397-bb277c9f-6a9a-4246-bf66-4598bf070e90.png)

** 추가적으로 하위 컨트롤러와 상위 컨트롤러 관계를 추상화 (의존성 역전) 하는 것까지 시도해보려 함

</details>

<details>
<summary> 
<h1>6. 가격 선택 뷰 (작성 예정)</h1>
</summary>
(Chez)

</details>








