#include <iostream>
#include <string>
#include <vector>

using namespace std;

const string DIGITS[] = {"零", "壹", "貳", "參", "肆", "伍", "陸", "柒", "捌", "玖"};
const string UNITS[] = {"", "拾", "佰", "仟"};

// 將 4 位數以下的數字 (1 ~ 9999) 轉成國字
string convertSection(int num) {
    string res = "";
    bool zeroFlag = false; // 用來標記是否已經遇到 0，避免重複輸出「零」
    int divisor = 1000;

    for (int i = 3; i >= 0; --i) {
        int d = num / divisor;
        num %= divisor;

        if (d > 0) {
            if (zeroFlag) {
                res += "零";
                zeroFlag = false;
            }
            res += DIGITS[d] + UNITS[i];
        } else {
            // 只有在前面已經有輸出非零數字的情況下，遇到 0 才標記
            if (!res.empty()) {
                zeroFlag = true;
            }
        }
        divisor /= 10;
    }
    return res;
}

string intToChinese(long long n) {
    if (n == 0) return "零";

    int yi = n / 100000000;           // 億
    int wan = (n % 100000000) / 10000; // 萬
    int ge = n % 10000;               // 個

    string res = "";

    // 1. 處理「億」
    if (yi > 0) {
        res += convertSection(yi) + "億";
    }

    // 2. 處理「萬」
    if (wan > 0) {
        // 如果有「億」，且「萬」的部分小於 1000 (例如 1億0050萬)，中間要補「零」
        if (yi > 0 && wan < 1000) {
            res += "零";
        }
        res += convertSection(wan) + "萬";
    } else if (yi > 0 && ge > 0) {
        // 如果有「億」，沒有「萬」，但有「個」 (例如 1億0000萬0050)，中間要補「零」
        res += "零";
    }

    // 3. 處理「個」
    if (ge > 0) {
        // 如果前面有「萬」或「億」，且個位節小於 1000 (例如 100821 -> 10萬 0821)，
        // 觀察範例輸出 #1：100821 -> 壹拾萬捌佰貳拾壹 (注意！這裡沒有補零)
        res += convertSection(ge);
    }

    return res;
}

int main() {
    long long n;
    // 多筆測資讀取，直到 EOF
    while (cin >> n) {
        cout << intToChinese(n) << "\n";
    }
    return 0;
}
