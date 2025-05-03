```java
public enum PieceState {
    READY, //대기중
    ACTIVE, //게임판 위에 있음
    CARRIED, //업혀 있음; 업힌 상태의 애도 ACTIVE랑 동일하게 사용해도 무관.
    GOAL //도착
}
```

Piece 상태 관리용