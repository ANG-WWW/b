#include <iostream>
#include <string>
using namespace std;

int hexCharToInt(char c) {
    if (c >= '0' && c <= '9') return c - '0';
    if (c >= 'A' && c <= 'F') return c - 'A' + 10;
    if (c >= 'a' && c <= 'f') return c - 'a' + 10;
    return 0;
}

int parseByte(const string& s, int pos) {
    return hexCharToInt(s[pos]) * 16 + hexCharToInt(s[pos + 1]);
}

int main() {
    string hexColor;
    while (cin >> hexColor) {
        int start = (!hexColor.empty() && hexColor[0] == '#') ? 1 : 0;
        int r = parseByte(hexColor, start);
        int g = parseByte(hexColor, start + 2);
        int b = parseByte(hexColor, start + 4);
        cout << r << ' ' << g << ' ' << b << '\n';
    }
    return 0;
}
