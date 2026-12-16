#include <algorithm>
#include <iomanip>
#include <iostream>
using namespace std;

int main() {
    double score;
    while (cin >> score) {
        double sum = score;
        double minVal = score;
        double maxVal = score;

        for (int i = 1; i < 7; ++i) {
            cin >> score;
            sum += score;
            if (score < minVal) minVal = score;
            if (score > maxVal) maxVal = score;
        }

        double result = sum - maxVal - minVal;
        cout << fixed << setprecision(1) << result << '\n';
    }
    return 0;
}
