#include <iostream>

using namespace std;

bool isPrime(long long x) {
    if (x < 2) {
        return false;
    }

    for (long long i = 2; i * i <= x; i++) {
        if (x % i == 0) {
            return false;
        }
    }

    return true;
}

int main() {
    long long n;

    while (cin >> n) {
        for (long long candidate = n - 1; candidate >= 2; candidate--) {
            if (isPrime(candidate)) {
                cout << candidate << "\n";
                break; 
            }
        }
    }

    return 0;
}
