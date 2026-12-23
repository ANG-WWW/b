#include <iostream>
#include <string>

using namespace std;

const string DIGITS[10] = {
    "零", "壹", "貳", "參", "肆",
    "伍", "陸", "柒", "捌", "玖"
};

const string UNITS[4] = {
    "仟", "佰", "拾", ""
};

string convertSection(int num) {
    int d[4] = {
        num / 1000,
        (num / 100) % 10,
        (num / 10) % 10,
        num % 10
    };

    string res = "";
    bool started = false;
    bool need_zero = false; 

    for (int i = 0; i < 4; i++) {
        if (d[i] != 0) {
            if (need_zero) {
                res += DIGITS[0]; 
                need_zero = false;
            }
            res += DIGITS[d[i]] + UNITS[i];
            started = true;
        } else {
            if (started) {
                need_zero = true;
            }
        }
    }

    return res;
}

int main() {
    long long n;


    while (cin >> n) {
        if (n == 0) {
            cout << DIGITS[0] << "\n";
            continue;
        }

        int yi = static_cast<int>(n / 100000000);
        int wan = static_cast<int>((n / 10000) % 10000);
        int ge = static_cast<int>(n % 10000);

        string ans = "";

        if (yi > 0) {
            ans += convertSection(yi) + "億";
        }
        if (wan > 0) {
            ans += convertSection(wan) + "萬";
        }
        if (ge > 0) {
            ans += convertSection(ge);
        }

        cout << ans << "\n";
    }

    return 0;
}
