#include <iostream>
using namespace std;

// Class Template
template <class T>

class Data
{
    T value;

public:

    Data(T v)
    {
        value = v;
    }

    void display()
    {
        cout << "Stored Value: " << value << endl;
    }
};

int main()
{
    Data<int> d1(100);

    Data<float> d2(25.5);

    Data<string> d3("Hello");

    cout << "--- Integer Data ---" << endl;
    d1.display();

    cout << "\n--- Float Data ---" << endl;
    d2.display();

    cout << "\n--- String Data ---" << endl;
    d3.display();

    return 0;
}
