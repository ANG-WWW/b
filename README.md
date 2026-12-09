#include <iostream>
#include <string>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    while (cin >> n) {
        string out;
        for (int i = 1; i <= n; ++i) {
            out += to_string(i);
            int rem = i % 3;
            if (rem == 1) {
                out += "+";
            } else if (rem == 2) {
                out += "--";
            } else {
                out += "***";
            }
        }
        cout << out << "\n";
    }
    return 0;
}
