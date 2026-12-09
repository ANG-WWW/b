#include <iostream>
#include <string>

using namespace std;

int main() {
    string s;
    
    // 讀取字串（使用 while 可同時相容單筆與多筆測資）
    while (cin >> s) {
        int n = s.length();
        
        // i 為子字串的起始索引 (0 到 n-1)
        for (int i = 0; i < n; i++) {
            // len 為子字串的長度 (1 到 n-i)
            for (int len = 1; len <= n - i; len++) {
                cout << s.substr(i, len) << "\n";
            }
        }
    }
    
    return 0;
}
