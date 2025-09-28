# GCINILE
TIBIYO TAKANGWANE STUDENT APPLICATION BURSARY AND TRACKING SYSTEM

#include <iostream>
#include <fstream>
#include <string>
using namespace std;

// Structure for basic student information
struct StudentInfo {
    string name;
    int age;
    string id;
    string course;
    float gpa;
    bool hasCompletedApplication;
};

// Base class
class Application {
protected:
    StudentInfo student;

public:
    void inputDetails() {
        cout << "Enter Student Name: ";
        getline(cin >> ws, student.name);
        cout << "Enter Student Age: ";
        cin >> student.age;
        cout << "Enter Student ID: ";
        cin >> student.id;
        cout << "Enter Course Name: ";
        cin >> student.course;
        cout << "Enter GPA: ";
        cin >> student.gpa;

        char complete;
        cout << "Have you completed your application? (y/n): ";
        cin >> complete;
        student.hasCompletedApplication = (complete == 'y' || complete == 'Y');
    }

    void saveToFile() {
        ofstream outFile("student_data.txt", ios::app);
        if (outFile.is_open()) {
            outFile << student.name << "," << student.age << "," << student.id << ","
                    << student.course << "," << student.gpa << "," 
                    << (student.hasCompletedApplication ? "Completed" : "Incomplete") << endl;
            outFile.close();
        } else {
            cout << "Error opening file!" << endl;
        }
    }

    void displayDetails() {
        cout << "\n--- Student Application Details ---" << endl;
        cout << "Name: " << student.name << endl;
        cout << "Age: " << student.age << endl;
        cout << "Student ID: " << student.id << endl;
        cout << "Course: " << student.course << endl;
        cout << "GPA: " << student.gpa << endl;
        cout << "Application Status: " << (student.hasCompletedApplication ? "Completed" : "Incomplete") << endl;
    }
};

// Derived class
class BursarySystem : public Application {
public:
    void processApplication() {
        if (!student.hasCompletedApplication) {
            cout << "Application is incomplete. Please reapply.\n" << endl;
            return;
        }

        if (student.gpa >= 3.0) {
            cout << "Congratulations! You are eligible for the bursary.\n" << endl;
        } else {
            cout << "Unfortunately, you are not eligible. Please try again next time.\n" << endl;
        }
    }

    void updateDetails() {
        char update;
        cout << "Do you want to update your GPA? (y/n): ";
        cin >> update;

        if (update == 'y' || update == 'Y') {
            cout << "Enter new GPA: ";
            cin >> student.gpa;
        }
    }

    void trackProgress() {
        cout << "\n--- Application Progress Tracker ---" << endl;
        if (!student.hasCompletedApplication) {
            cout << "Status: Incomplete. Reapply needed.\n";
        } else if (student.gpa >= 3.0) {
            cout << "Status: Approved and awarded.\n";
        } else {
            cout << "Status: Completed but not eligible. Try again.\n";
        }
    }

    void readFromFile() {
        cout << "\n--- Reading File Data ---\n";
        ifstream inFile("student_data.txt");
        string line;
        if (inFile.is_open()) {
            while (getline(inFile, line)) {
                cout << line << endl;
            }
            inFile.close();
        } else {
            cout << "No student data file found.\n";
        }
    }
};

// Login system
bool loginSystem() {
    string username, password;
    string correctUsername = "admin";
    string correctPassword = "1234";

    cout << "========== Tibiyo TAKANGWANE Login ==========\n";
    cout << "Username: ";
    cin >> username;
    cout << "Password: ";
    cin >> password;

    if (username == correctUsername && password == correctPassword) {
        cout << "Login successful. Welcome, " << username << "!\n\n";
        return true;
    } else {
        cout << "Invalid credentials. Access denied.\n";
        return false;
    }
}

// Main driver
int main() {
    if (!loginSystem()) {
        return 0; // Exit if login fails
    }

    int numStudents;
    cout << "Enter number of students to apply: ";
    cin >> numStudents;

    for (int i = 0; i < numStudents; i++) {
        cout << "\n=== Application for Student " << i + 1 << " ===" << endl;
        BursarySystem Bursary;
        Bursary.inputDetails();
        Bursary.displayDetails();
        Bursary.saveToFile();
        Bursary.processApplication();
        Bursary.updateDetails();
        Bursary.trackProgress();
    }

    // Optional: Display all records from file
    char viewAll;
    cout << "\nWould you like to read all stored student data? (y/n): ";
    cin >> viewAll;
    if (viewAll == 'y' || viewAll == 'Y') {
        BursarySystem viewer;
        viewer.readFromFile();
    }

    return 0;
}

