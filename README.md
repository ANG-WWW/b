#include <iostream>
#include <algorithm> // 用於 max, min

using namespace std;

int main() {
    int x;
    if (!(cin >> x)) {
        return 0;
    }

    int max_val = x;
    int min_val = x;

    while (cin >> x) {
        max_val = max(max_val, x);
        min_val = min(min_val, x);
    }

    cout << "max=" << max_val << "\n";
    cout << "min=" << min_val << "\n";

    return 0;
}
