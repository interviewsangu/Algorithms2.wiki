# 사용방법

- 템플릿을 사용하므로 정수형, 벡터형 등 대부분 가능하다.

#include <iostream>
#include <algorithm>
#include <vector>

using namespace std;

int main(void)
{
    int x = 10;
    int y = 20;

    vector<int> vec1(4, x); // x로 초기화된 4개의 원소를 가지는 벡터
    vector<int> vec2(6, y); // y로 초기화된 4개의 원소를 가지는 벡터

    swap(x, y);
    cout << x << " " << y << endl;

    swap(vec1, vec2);
    cout << vec1.size() << endl;
    cout << vec2.size() << endl;
}