public class GameManager

윷놀이 게임 하나를 관리하는 클래스입니다.

## Constructor

```java
GameManager gm = new GameManager(int boardAngle, int playerCount, int pieceCount)
	throws IllegalArgumentException
```

- `int boardAngle` : 게임판의 모양(몇각형)을 결정합니다.
- `int playerCount` : 플레이어의 수를 결정합니다 (2~4)
- `int pieceCount` : 플레이어당 말의 수를 결정합니다 (2~5)

## Properties

### 게임 기본 정보 관련

얘네 set 하려면 `resetGame()` 을 호출해서 상태를 `READY` 로 꼭 만들어야함

- `Board getBoard()` : 게임판 인스턴스를 가져옵니다
- `void setBoard(int boardAngle)`: 게임판을 새로 설정합니다
    - `READY` 상태가 아닐 때 호출할 경우 `IllegalStateException` 을 throw합니다
- `int getPlayerCount()` : 플레이어의 수를 가져옵니다
- `void setPlayerCount(int playerCount)`: 플레이어의 수를 새로 설정합니다.
    - `READY` 상태가 아닐 때 호출할 경우 `IllegalStateException` 을 throw합니다
    - 2~4명 사이의 인원을 설정하지 않으면 `IllegalArgumentException` 을 throw합니다
- `int getPieceCount()`: 플레이어당 말의 수를 가져옵니다.
- `void setPieceCount(int pieceCount)`: 플레이어의 말의 수를 새로 설정합니다.
    - `READY` 상태가 아닐 때 호출할 경우 `IllegalStateException` 을 throw합니다
    - 2~5개 사이의 개수를 설정하지 않으면 `IllegalArgumentException` 을 throw합니다

### 현재 게임들 상태 관련

- `GameState getState()`: 현재 게임의 상태를 가져옵니다.
- `Integer getWinner()`: 현재 게임의 승자를 가져옵니다.
    - `FINISHED` 상태가 아닐 때 호출할 경우 `null`을 리턴합니다.

현재 차례 관련
`PLAYING` 상태가 아닐 때 호출할 경우 `null`을 리턴합니다.

- `Integer getCurrentPlayer()`: 현재 차례의 플레이어를 가져옵니다.
- `Integer getCurrentYutCount()` : 현재 플레이어의 남은 윷 던지기 횟수를 가져옵니다.
- `Integer getCurrentMoveCount()`: 현재 플레이어의 남은 말 이동 횟수를 가져옵니다.
    - `getYutResult()` 에 sum 때린거랑 같은값임
- `List<Integer> getYutResult()`: 현재 플레이어의 윷 족보별 이동 가능 횟수를 가져옵니다.
    - index는 `Enum Yut` 의 ordinal 입니다 (빽도 - 0, 도 - 1, … 모 - 5)

말 관련
적절한 플레이어의 번호를 입력하지 않으면 `IllegalArgumentException` 을 throw합니다
`PLAYING` 상태가 아닐 때 호출할 경우 `IllegalStateException` 을 throw합니다

- `int getReadyPiecesCount(int owner)`: 지정한 플레이어의 대기 중인 말의 개수를 가져옵니다.
- `HashSet<Piece> getActivePieces(int owner)`: 지정한 플레이어의 게임판에 올라와 있는 말들을 가져옵니다.
- `int getGoalPiecesCount(int owner)`: 지정한 플레이어의 도착한 말의 개수를 가져옵니다.

## Methods

게임 상태 관련

- `void resetGame()`: 게임 정보를 리셋합니다. 상태를 `READY`로 바꿉니다.
- `void startGame()`: 게임을 시작합니다. 상태를 `PLAYING`으로 바꿉니다.

윷 던지기 관련
던진 윷은 리턴값으로 확인 가능하고, 내부에 저장됩니다. `getYutResult()`로 확인 가능
윷을 던질 수 있는 횟수가 남지 않았거나 `PLAYING`상태가 아닐 때 호출 할 경우 `IllegalStateException` 을 throw합니다. 던질 수 있는 횟수는 `getCurrentYutCount()`로 확인 가능
윷이나 모를 제외하고 던질 때 마다 던질 수 있는 횟수가 감소합니다.

- `Yut throwRandomYut()`: 랜덤 윷을 던집니다.
- `Yut throwSelectedYut(Yut selectedYut)`: 선택한 윷을 던집니다.

!!중요!! 항상 던질 수 있는 횟수 체크 후 호출

말 이동 관련

- `List<BoardSpace> getPossibleLocationsOfNewPiece()`: 남은 윷 족보로, 대기 중인 말이 1회 이후 이동 가능한 위치들을 리스트로 리턴합니다. 리스트의 각 index는 `Yut`의 ordinal 입니다. 해당 ordinal의 족보의 이동 가능 횟수가 없는 경우, `null`값이 담깁니다. 대기중인 말이 없을경우 `null` 리턴
- `List<BoardSpace> getPossibleLocations(Piece piece)`: 남은 윷 족보로, 해당 말이 1회 이후 이동 가능한 위치들을 리스트로 리턴합니다. 리스트의 각 index는 `Yut`의 ordinal 입니다. 해당 ordinal의 족보의 이동 가능 횟수가 없는 경우, `null`값이 담깁니다.
    - ex) [도 윷x2] 이렇게 저장되어있으면, 한칸 앞, 네칸 앞 이렇게 리턴
    - 해당 말이 현재 차례의 말이 아니면 `IllegalArgumentException`
    게임 상태가 `PLAYING`이 아니거나 해당 족보의 횟수가 없으면 `IllegalStateException`
- `void moveNewPiece(Yut yut)`: 대기 중인 말 하나를 해당 족보로 이동합니다.
- `void movePiece(Piece piece, Yut yut)`: 선택한 말 하나를 해당 족보로 이동합니다.
    - 말을 이동한 후에는 게임 상태가 갱신됩니다.
    게임 끝났는지 체크 → 끝났으면 상태를 `FINISHED` 로 바꿈
    윷 던질 수 있는 횟수랑 이동 가능 횟수 다 없으면 다음사람한테 차례 넘어감

!!중요!! 항상 족보로 이동 가능한지 체크 필요

옵저버 관련

- `void registerObserver(YutNoriObserver o)` : 옵저버 등록
- `void unregisterObserver(YutNoriObserver o)`: 옵저버 제거