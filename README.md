#include <iostream>
#include <string>
#include <vector>

using namespace std;

int main() {
    string s;
    // 讀取第一列的字串
    if (cin >> s) {
        int n = s.length();
        // 記錄哪些位置的字元需要被省略，預設皆為 false（不省略）
        vector<bool> skip(n, false);
        
        int pos;
        // 持續讀取第二列的所有正整數
        while (cin >> pos) {
            // 確認數字在有效範圍內（1 到 字串長度），超過則忽略
            if (pos >= 1 && pos <= n) {
                skip[pos - 1] = true; // 轉成 0-based 索引並標記省略
            }
        }
        
        // 依序輸出未被標記省略的字元
        for (int i = 0; i < n; i++) {
            if (!skip[i]) {
                cout << s[i];
            }
        }
        cout << endl;
    }
    
    return 0;
}
