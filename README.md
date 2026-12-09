#include <iostream>
#include <limits>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    long long x;
    long long max_val = numeric_limits<long long>::min();
    long long min_val = numeric_limits<long long>::max();
    int non_neg_count = 0;
    int neg_count = 0;

    while (cin >> x) {
        if (x == -9999) break;

        if (x > max_val) max_val = x;
        if (x < min_val) min_val = x;

        if (x >= 0) {
            non_neg_count++;
        } else {
            neg_count++;
        }
    }

    cout << max_val << "," << min_val << "," << non_neg_count << "," << neg_count << "\n";
    return 0;
}
