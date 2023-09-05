### 9095_1,2,3더하기
[문제링크](https://www.acmicpc.net/problem/9095)
- 주어진 정수를 1,2,3의 합으로 나타내는 방법의 수
- dp 배열을 만들어서 점화식으로 계산

```python
T = int(input())

for i in range(T):
  n = int(input())
  dp = [0] * (n+1)
  if n == 1:
    print(1)
  elif n == 2:
    print(2)
  elif n == 3:
    print(4)
  else:
    dp[1] = 1
    dp[2] = 2
    dp[3] = 4
    for j in range(4, n+1):
      dp[j] = dp[j-1] +dp[j-2]+dp[j-3]  
    print(dp[n])
```