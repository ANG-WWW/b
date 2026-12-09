#include <iostream>
#include <vector>
#include <string>
#include <sstream>
#include <algorithm>
#include <functional>

using namespace std;

int main() {
    string line;

    while (getline(cin, line)) {
        if (line.empty()) continue;

        stringstream ss(line);
        vector<int> prices;
        int x;

        while (ss >> x) {
            prices.push_back(x);
        }

        if (prices.empty()) continue;

        // 遇到單獨的 -9999 結束輸入
        if (prices.size() == 1 && prices[0] == -9999) {
            break;
        }

        // 由大到小排序
        sort(prices.begin(), prices.end(), greater<int>());

        long long total = 0;
        // 每兩件一組取較高價（排序後即索引 0, 2, 4...；奇數件最後一件也會被計入）
        for (size_t i = 0; i < prices.size(); i += 2) {
            total += prices[i];
        }

        cout << total << "\n";
    }

    return 0;
}
