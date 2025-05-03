```java
public interface YutNoriObserver {
    void onGameEnded(); //게임 끝날 때 발생
    void onTurnChanged(); //턴 넘어갈 때 발생
    void onYutStateChanged(); //윷 정보 변경 시 발생 (나오거나 쓰거나 초기화되거나 등등)
    void onPieceMoved(); //말 이동정보 변경 시 발생
}
```

게임 상태 옵저버 인터페이스