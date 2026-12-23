#include <iostream>

using namespace std;

int main() {
    double rate;
    int months;
    long long deposit;

    while (cin >> rate >> months >> deposit) {
        double total = 0.0;
        double actual_rate = rate / 100.0;

        for (int i = 0; i < months; i++) {
            total = (total + deposit) * (1.0 + actual_rate);
        }

        cout << static_cast<long long>(total) << "\n";
    }

    return 0;
} 

