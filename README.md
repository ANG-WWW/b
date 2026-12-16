#include <iostream>
using namespace std;

int main() {
    long long a, b, c;
    while (cin >> a >> b >> c) {
        if (a + b > c && a + c > b && b + c > a) {
            cout << "yes\n";
        } else {
            cout << "no\n";
        }
    }
    return 0;
}
