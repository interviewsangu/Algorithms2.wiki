1. max(), min()

2. max_element(), min_element()

 

3. swap(), swap_ranges(), copy(), fill()

 

4. reverse(), rotate(), random_shuffle()

 

5. for_each(), transform(), generate()

 

6. find(), find_if(), count(), count_if()

 

7. replace(), replace_if(), remove(), remove_if()

 

8. equal(), mismatch(), adjacent_find(), unique()

 

9. partition(), stable_partition()

 

10. sort()

 

11. binary_search(), lower_bound(), upper_bound()

 

12. merge(), set_union(), set_intersection(), set_difference(), set_symmetric_difference()

max() 함수와 min() 함수인데, 각각 최대값과 최소값을 의미하죠.
이 함수들은 매개변수를 2개 받아서 해당하는 값을 돌려줍니다.
더 풀어 쓰다면 max() 함수는 둘 중 큰 값을,
min() 함수는 둘 중 작은 값을 리턴합니다.
자료형은 비교가 가능한 것이라면 뭐든지 상관없습니다.

#include <iostream>
#include <algorithm>
using namespace std;

int main(){

int m, n;
cin >> m >> n;
cout << "max값: " << max(m, n) << endl;
cout << "min값: " << min(m, n) << endl;

return 0;
}

사용법은 무지 간단합니다.

417 314[엔터]
max값: 417
min값: 314
[커서]

이 함수는 사실 구조도, 구현도 간단한데다
딱히 이걸 쓰지 않아도 if문 한 줄로 같은 행동이 가능하긴 합니다.
더 심하면 삼항 연산자인 ?: 를 써도 되죠.
그래도 같은 값이나 식, 항을 두 번 쓰지 않아도 된다는 장점이 있습니다.

#include <iostream>
using namespace std;

int main(){

int size, val;
cin >> size;
int maxVal = 0, minVal = 1000;
for(int i=0; i<size; i++){
cin >> val;
if(maxVal < val) maxVal = val;
if(minVal > val) minVal = val;
}
cout << "max값: " << maxVal << endl << "min값: " << minVal << endl;

return 0;
}

최대값과 최소값을 구하는 예제를 봅시다. 이건 평소처럼 구한 겁니다.
먼저 입력할 정수값 개수를 size에 입력받은 후, 그 횟수만큼 입력받습니다.
다만, 입력받는 값이 0 이상 1000 이하라는 가정이 있습니다.
그렇게 하면 구하기가 쉬운데, 처음에 최대값 변수와 최소값 변수를
가능한 하한, 상한으로 초기화한 후 매 입력마다 갱신해 줍니다.

5[엔터]
2 10 8 6 4[엔터]
max값: 10
min값: 2
[커서]

그럼 이제 이 예제를 방금 배운 함수를 사용해서 바꿔 봅시다.

#include <iostream>
#include <algorithm>
using namespace std;

int main(){

int size, val;
cin >> size;
int maxVal, minVal;
cin >> val;
maxVal = minVal = val;
for(int i=1; i<size; i++){
cin >> val;
maxVal = max(maxVal, val);
minVal = min(minVal, val);
}
cout << "max값: " << maxVal << endl << "min값: " << minVal << endl;

return 0;
}

일단, 바뀐 부분이 헤더 파일 선언 구문 외에 2군데가 있는데
빨간 부분은 algorithm 헤더 파일이랑은 상관이 없지만,
첫 번째 입력값을 최대, 최소값 변수의 초기값으로 주어서
입력받는 값의 범위가 어떻든 간에 상관없에 만들어 준 것입니다.
파란 부분이 최대값, 최소값 갱신 부분을 바꾼 것이죠.

그렇게 많이 단순해지지 않은 것 같은데...? 라고 생각하신다면,
예제를 바꿔 봅시다. 절댓값의 최대, 최소값을 구하는 것으로요.

#include <iostream>
#include <algorithm>
#include <cmath>
using namespace std;

int main(){

int size, val;
cin >> size;
int maxVal, minVal;
cin >> val;
maxVal = minVal = abs(val);
for(int i=1; i<size; i++){
cin >> val;
maxVal = max(maxVal, abs(val));
minVal = min(minVal, abs(val));
}
cout << "max값: " << maxVal << endl << "min값: " << minVal << endl;

return 0;
}

"cmath" 또는 "math.c" 헤더 파일에 있는 abs() 함수는 절댓값을 리턴합니다.
구문은 비슷하죠. 그러나 아까처럼 if문으로 작성했을 경우
"abs(val)"라는 식을 한 줄에 2번씩 썼어야 하죠?
이렇게 중복해서 쓸 필요가 없어서 유용한 경우가 많습니다.

5[엔터]
-2 4 -6 8 -10[엔터]
max값: 10
min값: 2
[커서]

간단한 입출력 예제.

원래는 글 내용을 더 길게 쓰려고 했는데, 생각보다 길어졌네요.
첫글이므로 내용을 끊도록 하겠습니다.
