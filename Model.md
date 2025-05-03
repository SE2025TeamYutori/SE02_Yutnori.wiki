# view, controller 개발 참고용 문서

공통 참고 사항: get으로 받는 컬렉션류는 전부 immutable로 리턴함. 에러나면 이거 체크해보시면 좋을듯

test/Controller_test_cli.java ⇒ 이거 cli view 샘플인데 대충 사용법 체크하시면 좋을듯

#### 아주 나이브한 사용법
- `GameManager` 인스턴스 생성
- `YutNoriObserver` 구현한 클래스 `GameManager` 에 등록
- `startGame()` 호출
- 윷 던지기/말 이동하기 중에 하고싶은거 조건 체크 잘 하면서 계속 호출하면 됨
- 각 상태를 얻는 방법?
    - 말 위치
        1. `getActivePiece[플레이어]`로 말들 가져옴
        2. 대충 그거중에 하나 `p` 라고 치면, `p.getLocation()` 으로 BoardSpace 인스턴스 가져옴
        3. `getBoard().getSpaces().indexOf(p.getLocation())` 로 몇번 칸에 있는지 확인 가능
        
        ⇒ 너무 복잡하긴 한데.. 모델 코드 뭔가 안건드리는게 나을거같아서 일단 냅둘게요. 필요하다고 생각되시면 말씀해주시면 구현 할게요. (한다면 아마 Board에 `getSpaceIndexOf(Piece p)` 이런식으로 할듯)
        
    - 나머지는 다 getter로 쉽게 가져올 수 있을 것 같아요

### GameManager
- [GameManager](https://github.com/SE2025TeamYutori/SE02_Yutnori/wiki/GameManager)
- [GameState](https://github.com/SE2025TeamYutori/SE02_Yutnori/wiki/GameState)
- [YutNoriObserver](https://github.com/SE2025TeamYutori/SE02_Yutnori/wiki/YutNoriObserver)

### Board
- [Board](https://github.com/SE2025TeamYutori/SE02_Yutnori/wiki/Board)
- [RegularBoard](https://github.com/SE2025TeamYutori/SE02_Yutnori/wiki/RegularBoard)
- [BoardSpace](https://github.com/SE2025TeamYutori/SE02_Yutnori/wiki/BoardSpace)
- [BoardPath](https://github.com/SE2025TeamYutori/SE02_Yutnori/wiki/BoardPath)

### Piece
- [Piece](https://github.com/SE2025TeamYutori/SE02_Yutnori/wiki/Piece)
- [PiceState](https://github.com/SE2025TeamYutori/SE02_Yutnori/wiki/PiceState)

### Yut
- [Yut](https://github.com/SE2025TeamYutori/SE02_Yutnori/wiki/Yut)
