<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="정렬 속도 비교. 다섯 가지 정렬의 걸린 시간 재기. Java" width="100%">
</picture>

# 정렬 알고리즘 속도 비교

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

같은 무작위 숫자를 다섯 가지 방법으로 정렬하고 **걸린 시간으로 등수를 매깁니다.** 2018년에 정렬을 공부하며 만들었습니다.

| 정렬 | 평균 | 최악 |
|---|---|---|
| 버블, 선택, 삽입 | O(n²) | O(n²) |
| 퀵 | O(n log n) | O(n²) |
| 합병 | O(n log n) | O(n log n) |

## 실행

```bash
javac -encoding MS949 *.java
java Main
```

숫자의 개수를 넣으면 0~9999 사이의 값을 만들어 비교합니다. 한 번씩 돌린 예입니다.

| 등수 | 10개 | 5,000개 |
|---|---|---|
| 1 | 선택 3.7µs | 합병 1.8ms |
| 2 | 삽입 4.9µs | 퀵 2.9ms |
| 3 | 버블 4.9µs | 삽입 21.6ms |
| 4 | 퀵 11.2µs | 버블 38.8ms |
| 5 | 합병 12.5µs | 선택 43.6ms |

**개수가 적을 때는 단순한 정렬이, 많을 때는 합병이 앞섰습니다.** 숫자는 컴퓨터와 실행할 때마다 달라집니다.

## 알아 둘 점
**퀵 정렬에는 버그가 있습니다.** 숫자가 두 개 남았을 때 자리를 바꾸다가 값 하나가 사라져 결과가 틀립니다. 퀵의 시간은 참고만 합니다.

한 번만 재고 바로 비교하므로 JVM의 예열이 결과에 섞입니다. 순위의 흐름을 보는 용도이며, 정확한 측정에는 JMH 같은 도구를 씁니다.

그림으로 보는 설명은 [computer-science의 정렬 문서](https://github.com/dlrfdnwkd/computer-science/tree/main/Algorithm/Sorting-algorithm)에 있습니다.
