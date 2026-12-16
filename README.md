#include <iostream>
#include <string>

using namespace std;

int main() {

    const string zodiac[12] = {
     "鼠", "牛", "虎", "兔", "龍", "蛇",
    "馬", "羊", "猴", "雞", "狗", "豬"
    };

    long long year;


 while (cin >> year) {

        int index = ((year - 4) % 12 + 12) % 12;
        cout << zodiac[index] << "\n";
    }

    return 0;
}

