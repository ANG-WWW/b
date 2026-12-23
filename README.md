#include <iostream>
#include <vector>
#include <string>
#include <sstream>
#include <algorithm> // 用於 std::sort
#include <iomanip>   // 用於 std::fixed 與 std::setprecision

using namespace std;

int main() {
    string line;
    
    // 每次讀取一整列，直到輸入結束 (EOF)
    while (getline(cin, line)) {
        // 如果讀到空行就跳過
        if (line.empty()) continue;

        stringstream ss(line);
        int mode;
        
        // 讀取該列的第一個整數 (0: 升冪, 1: 降冪)
        if (!(ss >> mode)) continue;

        vector<double> nums;
        double val;
        
        // 依序讀取剩下的浮點數並存入 vector
        while (ss >> val) {
            nums.push_back(val);
        }

        // 依據 mode 進行排序
        if (mode == 0) {
            // 升冪排序 (由小到大)
            sort(nums.begin(), nums.end());
        } else if (mode == 1) {
            // 降冪排序 (由大到小)
            sort(nums.begin(), nums.end(), greater<double>());
        }

        // 輸出結果，保留小數點後 2 位，數字間以空白隔開
        cout << fixed << setprecision(2);
        for (size_t i = 0; i < nums.size(); ++i) {
            if (i > 0) cout << " ";
            cout << nums[i];
        }
        cout << "\n";
    }

    return 0;
}
