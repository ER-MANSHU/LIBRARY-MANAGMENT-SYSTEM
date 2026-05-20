#include <iostream>
#include <vector>

using namespace std;

class Book {

public:

    int id;
    string title;
    string author;
    bool issued;

    Book(int i, string t, string a) {

        id = i;
        title = t;
        author = a;
        issued = false;
    }
};

class Library {

private:

    vector<Book> books;

public:

    void addBook() {

        int id;
        string title, author;

        cout << "Enter Book ID: ";
        cin >> id;

        cin.ignore();

        cout << "Enter Book Title: ";
        getline(cin, title);

        cout << "Enter Author Name: ";
        getline(cin, author);

        books.push_back(Book(id, title, author));

        cout << "Book Added Successfully" << endl;
    }

    void displayBooks() {

        if(books.empty()) {

            cout << "No Books Available" << endl;
            return;
        }

        for(auto &book : books) {

            cout << endl;
            cout << "Book ID: " << book.id << endl;
            cout << "Title: " << book.title << endl;
            cout << "Author: " << book.author << endl;

            if(book.issued) {
                cout << "Status: Issued" << endl;
            }
            else {
                cout << "Status: Available" << endl;
            }
        }
    }

    void issueBook() {

        int id;

        cout << "Enter Book ID: ";
        cin >> id;

        for(auto &book : books) {

            if(book.id == id) {

                if(book.issued) {

                    cout << "Book Already Issued" << endl;
                }
                else {

                    book.issued = true;

                    cout << "Book Issued Successfully" << endl;
                }

                return;
            }
        }

        cout << "Book Not Found" << endl;
    }

    void returnBook() {

        int id;

        cout << "Enter Book ID: ";
        cin >> id;

        for(auto &book : books) {

            if(book.id == id) {

                if(book.issued) {

                    book.issued = false;

                    cout << "Book Returned Successfully" << endl;
                }
                else {

                    cout << "Book Was Not Issued" << endl;
                }

                return;
            }
        }

        cout << "Book Not Found" << endl;
    }
};

int main() {

    Library lib;

    int choice;

    do {

        cout << endl;
        cout << "===== LIBRARY MANAGEMENT =====" << endl;

        cout << "1. Add Book" << endl;
        cout << "2. Display Books" << endl;
        cout << "3. Issue Book" << endl;
        cout << "4. Return Book" << endl;
        cout << "5. Exit" << endl;

        cout << "Enter Choice: ";
        cin >> choice;

        switch(choice) {

        case 1:
            lib.addBook();
            break;

        case 2:
            lib.displayBooks();
            break;

        case 3:
            lib.issueBook();
            break;

        case 4:
            lib.returnBook();
            break;

        case 5:
            cout << "Exiting..." << endl;
            break;

        default:
            cout << "Invalid Choice" << endl;
        }

    } while(choice != 5);

    return 0;
}
