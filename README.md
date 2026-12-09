#include <iostream>

using namespace std;

int main() {
    int n;
    if (!(cin >> n)) return 0;

    for (int i = 0; i < n; i++) {
        int A, B, T;
        cin >> A >> B >> T;

        if (A == B) {
            cout << "DRAW\n";
        } else if (T == 1) {
            // 比大：數值較大者獲勝
            if (A > B) {
                cout << "A Win\n";
            } else {
                cout << "B Win\n";
            }
        } else if (T == -1) {
            // 比小：數值較小者獲勝
            if (A < B) {
                cout << "A Win\n";
            } else {
                cout << "B Win\n";
            }
        }
    }

    return 0;
}
