#include <iostream>
#include <string>

using namespace std;

int main() {
    string line;


    while (getline(cin, line)) {

        for (size_t i = 0; i < line.size(); i++) {
            char c = line[i];

            if (c >= 'A' && c <= 'Z') {
                line[i] = (c - 'A' + 13) % 26 + 'A';
            } else if (c >= 'a' && c <= 'z') {
                line[i] = (c - 'a' + 13) % 26 + 'a';
            }

        }

        cout << line << "\n";
    }

    return 0;
}

