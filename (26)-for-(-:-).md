#include <iostream>
#include <vector>

using namespace std;

int main()
{
    vector<int> arr(10, 3);


    for (int a : arr){
        cout << a;      // 3333333333
    }

}