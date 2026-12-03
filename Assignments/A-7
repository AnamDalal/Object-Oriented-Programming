#include <iostream>
using namespace std;

class Person
{
protected:
    string name;
    int age;
    string contact;

public:

    void getPersonDetails()
    {
        cout << "Enter Name: ";
        cin >> name;

        cout << "Enter Age: ";
        cin >> age;

        cout << "Enter Contact Number: ";
        cin >> contact;
    }
};

class Student : public Person
{
    int rollNo;
    string branch;

public:

    void getStudentDetails()
    {
        getPersonDetails();

        cout << "Enter Roll Number: ";
        cin >> rollNo;

        cout << "Enter Branch: ";
        cin >> branch;
    }

    void display()
    {
        cout << "\n--- Student Information ---" << endl;
        cout << "Name: " << name << endl;
        cout << "Age: " << age << endl;
        cout << "Contact: " << contact << endl;
        cout << "Roll Number: " << rollNo << endl;
        cout << "Branch: " << branch << endl;
    }
};

int main()
{
    Student s1;

    s1.getStudentDetails();
    s1.display();

    return 0;
}
