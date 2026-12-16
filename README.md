#include <iostream>
#include <algorithm>

using namespace std;

int main() {
    long long s[3];

    while (cin >> s[0] >> s[1] >> s[2]) {

        sort(s, s + 3);

        long long a = s[0], b = s[1], c = s[2];


        if (a + b <= c) {
            cout << "不成立！\n";
        } else {

            long long left = a * a + b * b;
            long long right = c * c;

            if (left == right) {
                cout << "直角三角形\n";
            } else if (left > right) {
                cout << "銳角三角形\n";
            } else {
                cout << "鈍角三角形\n";
            }
        }
    }

    return 0;
}
