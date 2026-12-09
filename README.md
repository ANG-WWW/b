#include <iostream>
#include <vector>
#include <string>
#include <sstream>
using namespace std;
int main() {
    string line;
    // 1. 每次讀取一整列
    while (getline(cin, line)) {
        // 避免讀到空白行（例如 Windows/Linux 換行符號差異造成的空字串）
        if (line.empty()) continue;

        stringstream ss(line);
        vector<int> nums;
        int x;
        // 2. 將該列的所有整數依序存入 vector
        while (ss >> x) {
            nums.push_back(x);
        }
        
        // 如果該列沒有數字，跳過
        if (nums.empty()) continue;
        
        // 3. 判斷終止條件：若該列只有一個數字且為 -9999 就停止
        if (nums.size() == 1 && nums[0] == -9999) {
            break;
        }
        
        // 4. 從最後一個數字往前輸出
        for (int i = nums.size() - 1; i >= 0; i--) {
            cout << nums[i];
            if (i > 0) {
                cout << " "; // 數字之間補空格，最後一個數字後面不加空格
            }
        }
        cout << "\n";
    }
    return 0;
}
