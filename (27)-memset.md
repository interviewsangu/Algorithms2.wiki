C++에서는 보통 배열을 선언하면 디폴트 값으로 초기화 되어있는데, 
초기화된 값을 2번 사용해야 하는 경우 memset을 사용하게 된다.

#include<cstring>

bool check[1001];

int main()
{
    memset(check, false, sizeof(check));
}