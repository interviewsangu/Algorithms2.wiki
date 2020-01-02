# min_element(), max_element()
- 포인터를 반환하기 때문에 결과값을 보기 위해서는 '*'을 꼭 붙여줘야 한다.

#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

int main() {
    vector<int> vec;

    vec.push_back(1);
    vec.push_back(3);
    vec.push_back(4);
    vec.push_back(5);
    vec.push_back(2);

    cout << *min_element(vec.begin(), vec.end()) << endl;
    cout << *max_element(vec.begin(), vec.end()) << endl;
}
