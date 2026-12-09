#include <iostream>
#include <vector>
#include <string>
#include <sstream>
#include <algorithm>

using namespace std;

int main() {
    string line;

    // 逐列讀取輸入（相容單筆與多筆測資）
    while (getline(cin, line)) {
        if (line.empty()) continue;

        stringstream ss(line);
        vector<int> nums;
        int x;
        int max_val = 0;

        // 1. 存入該列所有正整數並找出最大值
        while (ss >> x) {
            nums.push_back(x);
            if (x > max_val) {
                max_val = x;
            }
        }

        if (nums.empty()) continue;

        // 2. 針對每個數字繪製向右對齊的星號長條
        for (int n : nums) {
            int spaces = max_val - n;

            // 先補齊左側空白
            for (int i = 0; i < spaces; i++) {
                cout << ' ';
            }

            // 再印出 n 個星號
            for (int i = 0; i < n; i++) {
                cout << '*';
            }

            cout << '\n';
        }
    }

    return 0;
}
