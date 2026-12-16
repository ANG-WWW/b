#include <algorithm>
#include <iostream>
using namespace std;

long long floorSqrt(long long x) {
    long long r = 0;
    while ((r + 1) * (r + 1) <= x) {
        ++r;
    }
    return r;
}

int main() {
    long long a, b;
    while (cin >> a >> b) {
        long long L = min(a, b);
        long long R = max(a, b);

        long long hi = floorSqrt(R);
        long long lo = floorSqrt(L - 1);
        long long ans = hi - lo;
        if (ans < 0) ans = 0;

        cout << ans << '\n';
    }
    return 0;
}

