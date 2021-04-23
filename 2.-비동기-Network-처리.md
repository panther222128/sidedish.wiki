Alamofire는 비동기 네트워크 처리, 즉 앱이 run loop에서 다른 수행작업과 달리 네트워크 처리를 돕는다는 의미로 해석할 수 있다.

그런데 Alamofire가 돌아가는 내부에서 Combine 혹은 RxSwift를 사용하는 이유는 Alamofire를 통해 **데이터를 주고 받는 과정**에서

1. Chaining
2. Parellel

두 가지가 가능하다. 게다가 combine의 operator를 활용할 수 있다.

-----

예를 들어 음악을 들을 수 있고 검색도 가능한 앱이 있다고 가정할 때, 음악을 재생하던 중 음악을 검색하면 음악이 끊기는 경우 sync이다. 그런데 음악을 재생하던 중 음악이 끊기지 않고 음악 검색 결과가 나온다면 Alamofire의 async이다. 음악 검색 결과는 가수의 대표 앨범 표지와 가수 이름이 나온다고 가정했을 때, 대표 앨범과 가수 이름이 병렬로 처리되지 않는다면 **Alamofire 내부에 데이터를 처리하는 방식이 sync**이다. 만약 대표 앨범 표지와 가수 이름이 병렬로 처리된다면 **Alamofire 내부에 데이터를 처리하는 방식이 async(Combine async)**인 것이다.

<https://www.vadimbulavin.com/modern-networking-in-swift-5-with-urlsession-combine-framework-and-codable/>