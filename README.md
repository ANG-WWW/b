#include <iostream>
#include <iomanip>
#include <string>

using namespace std;

int main() {
    double h, w;

    cout << fixed << setprecision(1);

    while (cin >> h >> w) {
        double m = h / 100.0;
        double bmi = w / (m * m);

        string status;
        if (bmi < 18.5) {
            status = "體重過輕";
        } else if (bmi < 24.0) {
            status = "正常範圍";
        } else if (bmi < 27.0) {
            status = "異常範圍:過重";
        } else if (bmi < 30.0) {
            status = "異常範圍:輕度肥胖";
        } else if (bmi < 35.0) {
            status = "異常範圍:中度肥胖";
        } else {
            status = "異常範圍:重度肥胖";
        }

        cout << bmi << " " << status << "\n";
    }

    return 0;
}
