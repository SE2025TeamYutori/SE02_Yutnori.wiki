```java
class BoardPath implements Iterable<BoardSpace> {
    BoardPath(List<BoardSpace> path); //생성자

		// List의 그것들과 같음
    BoardSpace get(int index);
    int size();
		int indexOf(BoardSpace space);
}
```

경로는 나타내는 클래스. 인스턴스 비교용으로 만듬

직접 생성 불가

Iterable 구현해서 for문이나 foreach 사용 가능