#include <iostream>
#include <string>

using namespace std;

int main() {
    int q;

    if (!(cin >> q)) {
        return 0;
    }

    string num = "1";

    for (int i = 0; i < q; i++) {
        string op;
        cin >> op;

        if (op == "LS") {
            if (num != "0") {
                num.push_back('0');
            }
        } else if (op == "RS") {
            if (num.size() > 1) {
                num.pop_back();
            } else {
                num = "0";
            }
        } else if (op == "Rp") {
            char x;
            cin >> x;
            num.back() = x;
        }
    }

    cout << num << "\n";

    return 0;
}
