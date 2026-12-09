#include <iostream>
#include <string>

using namespace std;

int main() {
    string s;
    // 持續讀取每一列的加密字串，直到輸入結束
    while (cin >> s) {
        for (char c : s) {
            if (c >= 'A' && c <= 'Z') {
                // 大寫字母向前位移 3 格（加上 26 避免負數取模出錯）
                c = (c - 'A' - 3 + 26) % 26 + 'A';
            } else if (c >= 'a' && c <= 'z') {
                // 小寫字母向前位移 3 格
                c = (c - 'a' - 3 + 26) % 26 + 'a';
            }
            cout << c;
        }
        cout << '\n';
    }

    return 0;
}
