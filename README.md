# Student-Record-Management-

#include <iostream>
#include <string>
#include "BST.h"

using namespace std;

class Student {
    public:
    int id;
    double grade;

    Student() : id(0), grade(0.0) {}

    Student(int i, double g): id(i), grade(g) {}

    bool operator==( Student& s)  {
        return id == s.id;
    }

    bool operator<( Student& s){
        return id < s.id;
    }

    bool operator>(Student& s){
        return id > s.id;
    }

    friend ostream& operator<<(ostream&,  Student&);
};

ostream& operator<<(ostream& os, Student& s) {
    os << "ID: " << s.id << " Grade: " << s.grade << endl;
    return os;
}

int main() {
    BST<Student> tree;
    int choice; bool go = true;
    


    while (go) {
        cout << "=== Simple BST menu ===" << endl;
        cout << "1. Insert element into the tree" << endl;
        cout << "2. Search for an element" << endl;
        cout << "3. Display students in ascending order "  << endl;
        cout << "0. Exit "  << endl ;
        cout << "Your choice: ";
        cin >> choice;

         if (cin.fail()) {
            cin.clear();
            cin.ignore(10000, '\n');
            cout << "Invalid input. Please enter a number.\n";
            continue;
        } 

        if (choice == 1) {
            int id;
            double grade;
            cout << "Enter ID and grade: ";
            cin >> id;
            cin >> grade;
            Student s(id, grade);
            tree.insert(s);
            cout << "Inserted.\n" << endl << endl << endl; 
        } else if (choice == 2) {
            int id;
            cout << "Enter student iD to search: "; 
            cin >> id;
            Student temp(id, 0); // Grade doesn't matter for comparison
            node<Student>* result = tree.search(temp);
            if (result)
                cout << "Student found: " << result->info << endl << endl << endl;
            else
                cout << "Student not found." << endl << endl << endl;
        } else if (choice == 3) {
            cout << "Inorder traversal : " << endl;
            tree.preorder();
            cout << endl << endl << endl;
        } else if (choice == 0) {
            cout << "Exiting program. " << endl ;
            go = false;
        } else {
            cout << "Invalid choice. Try again." << endl << endl << endl;
        }
    }

    return 0;
}
