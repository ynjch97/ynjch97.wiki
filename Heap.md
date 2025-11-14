# 1. Heap
- 최솟값 또는 최댓값을 빠르게 찾아내기 위해 완전이진트리 형태로 만들어진 자료구조
- 공식(배열의 인덱스를 이용)
   - 최소힙 부모 노드의 왼쪽 자식은 nX2+1, 오른쪽 자식은 nX2+2
   - 자식 노드의 부모 = (n-1)/2 의 몫
- 참고 [https://st-lab.tistory.com/225](https://st-lab.tistory.com/225)
![부모 노드와 자식 노드](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbaNi4n%2FbtqZ2csFHgz%2Fb7JeFBrQIKik1B0pmx4HJk%2Fimg.png)

## 1-1. Heap과 List
- 리스트 : data가 많아 질 경우 데이터를 우선순위에 기반해 전체 비교를 거쳐 알맞은 자리를 찾고, 그 자리에 넣기 위해 전체 자료를 밀어내야 함
- 연결리스트 : data가 많아 질 경우 노드 간의 연결을 거쳐 모든 노드에 접근하여 비교 연산을 해야 함
- 비용이 매우 크다 -> 힙을 이용해 우선순위 큐를 구현하는 것이 바람직

# 2. PriorityQueue로 정렬하기
- 힙 자료구조를 기반으로 구현된 우선순위 큐를 이용해 배열 정렬하기
``` java
import java.util.PriorityQueue; //import

int[] arr = {3, 6, 2, 9, 7, 5};
PriorityQueue<Integer> heap = new PriorityQueue<>();

// 1. 배열을 힙으로 만든다
for (int i=0; i<arr.length; i++) {
    heap.add(arr[i]);
}

// 2. 힙에서 우선순위가 가장 높은 원소(root 노드)를 하나씩 뽑는다
for (int i=0; i<arr.length; i++) {
    arr[i] = heap.poll();
}
```
- 힙을 만들기 위해 별도의 공간을 마련하는 방법은 메모리를 그만큼 잡아줘야 하기 때문에 비효율적
- 추가적인 메모리 공간을 생성하지 않고 원본 배열 안에서 정렬하기 위해 아래 방식 사용

# 3. Heap으로 정렬하기
- 배열을 힙 트리 상태로 만들어 > 힙 트리 형태의 배열을 정렬

## 3-1. Heap으로 오름차순 정렬하기
- 최대힙을 구성하여 root 노드가 항상 큰 값을 가지게 만들고 > 최대힙에서 root 노드 값(큰 값)을 하나씩 삭제하며 뒤에서부터 배치하여 정렬
![최대힙 만들기](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbPuVM8%2FbtqZ0tCzTir%2F0VXEdBYQtztLXB31XpnH8k%2Fimg.png)
- 가장 작은 서브 트리부터 최대 힙을 만족하도록 순차적으로 진행
- 힙을 만드는 과정 = heapify = sift-down
- 참고 [https://st-lab.tistory.com/225](https://st-lab.tistory.com/225)

### 3-1-1. heapify 알고리즘 작성
``` java
public class HeapSort() {
    // 1. 부모 인덱스를 얻는 함수
    private static int getParent(int child) {
        return (child - 1) / 2;
    }

    // 2. 두 인덱스의 원소를 교환하는 함수
    private static void swap(int[] a, int i, int j) {
        int temp = a[i];
        a[i] = a[j];
        a[j] = temp;
    }
    
    // 3. 힙을 만드는 함수
    private static void heapify(int a[], int parentIndex, int lastIndex) {
        /* 3-1. 변수 선언
        현재 트리에서 부모노드의 자식노드 Index를 각각 구한다.
        현재 부모 Index를 가장 큰 값을 가지고 있다고 가정한다.
        */
        int leftChildIndex = 2 * parentIndex + 1;
        int rightChildIndex = 2 * parentIndex + 2;
        int largestIndex = parentIndex;

        /* 3-2. left child node 와 비교
        자식노드 Index가 끝의 원소 Index를 넘어가지 않으며 && 가장 큰 Index의 값 보다 왼쪽 자식노드의 값이 더 클 경우 
        가장 큰 Index를 왼쪽 자식노드 Index로 바꿔준다.
        */
        if (leftChildIndex < lastIndex && a[largestIndex] < a[leftChildIndex]) {
            largestIndex = leftChildIndex;
        }

        /* 3-3. right child node 와 비교
        자식노드 Index가 끝의 원소 Index를 넘어가지 않으며 && 가장 큰 Index의 값 보다 오른쪽 자식노드의 값이 더 클 경우 
        가장 큰 Index를 오른쪽 자식노드 Index로 바꿔준다.
        */
        if (rightChildIndex < lastIndex && a[largestIndex] < a[rightChildIndex]) {
            largestIndex = rightChildIndex;
        }

        /* 3-4. 자식노드와 부모노드 교환
        largestIndex와 부모노드가 같지 않다는 것은 위의 비교 과정에서 현재 부모노드 보다 큰 값이 존재한다는 뜻
        해당 자식노드와 부모노드를 교환 해주고, 교환된 자식노드를 부모노드로 삼은 서브 트리를 검사하도록 재귀 호출한다.
        */
        if (largestIndex != parentIndex) {
            swap(a, largestIndex, parentIndex);
			heapify(a, largestIndex, lastIdx); // 아래 노드 탐색
        }
    }
}
```

### 3-1-2. 함수 호출하기
- 가장 첫 번째로 검사하는 노드는 '가장 마지막 노드의 부모 노드 서브트리'
- 배열 {3, 7, 5, 4, 2, 8} 에서 가장 마지막 노드는 8, Index는 5
- 마지막 노드의 부모 노드 Index = 2 ((n-1)/2 의 몫)
- 즉, arr[2], arr[1]의 서브트리를 검사하고, 마지막으로 arr[0]에 대한 서브트리(사실상 전체 트리)를 검사하는 것
``` java
public class HeapSort() {
    public static void heapsort(int[] arr) {
        int size = arr.length;

        /* 실행 조건
        부모노드와 heapify 과정에서 음수가 발생하면 잘못된 참조가 발생되므로
        원소가 1개이거나 0개일 경우에는 정렬할 필요가 없으므로 바로 함수를 종료
        */
        if (size < 2) {
            return;
        }

        // 가장 마지막 노드의 부모노드 Index
        int parentIdx = getParent(size -1);

        // 최대힙 만들기
        for (int i=parentIdx; i>=0; i--) {
            // 부모노드(i) Index를 1씩 줄이면서 heap 조건을 만족시키도록 재구성
            heapify(a, i, size-1); // 위로 탐색
        }
    }
    
    // 힙을 만드는 함수
    private static void heapify(int[] a, int parentIdx, int lastIdx) {
        // 생략 ...
    }
}
```
