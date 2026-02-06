#include <iostream>
#include <vector>
#include <string>
#include <algorithm>
using namespace std;

class Book
{	
public:
	int id;
	string author,title;
	bool isAvailable;
    
    Book(int i,string t,string a)
    {
		id=i;
		title=t;
		author=a;
		isAvailable=true;
	}
	
};

class User 
{
	public:
		int userId;
		string name;
		vector <int>borrowedBooks;
		
		User(int id, string n) 
		{
		   userId=id;
		   name=n;	
		}
};

class Library
{
	private:
		vector<Book>books;
		vector<User>users;
		
		public:
			void addUser()
			{
				int id;
				string name;
				cout<<"Enter User ID:"<<endl;
				cin>>id;
				cin.ignore();
				cout<<"Enter User Name:"<<endl;
				getline(cin,name);
				users.push_back(User(id,name));
				cout<<"User added successfully:"<<endl;
			}
			
			void addBook()
			{
				int id;
				string title,author;
				cout<<"Enter Books ID:"<<endl;
				cin>>id;
				cin.ignore();
				cout<<"Enter Books Title:"<<endl;
				getline(cin,title);
				cout<<"Enter Books Author:"<<endl;
				getline(cin,author);
				books.push_back(Book(id,title,author));
				cout<<"Book added successfully"<<endl;
			}
			
			void displayBooks()
			{
			   for (vector<Book>::iterator it = books.begin(); it != books.end(); ++it)
			   {
                  cout << "ID: " << it->id<< " | Title: " << it->title<< " | Author: " << it->author << " | Status: " << (it->isAvailable ? "Available" : "Borrowed") << endl;
               }	
            }


				
			
			
			void searchBook()
			{
				int id;
				cout<<"Enter the Books ID"<<endl;
				cin>>id;
				bool found=false;
				for (size_t i = 0; i < books.size(); i++)
				 {
                 if (books[i].id == id)
				  {
                 cout << "Found: " << books[i].title << " by " << books[i].author << endl;
                 found = true;
                 break;
                 }
                 }

				if(!found)
					cout<<"Book not found."<<endl;
			}
			
			void borrowBook()
			{
				int userId, bookId;
				cout<<"Enter User Id:"<<endl;
				cin>>userId;
				cout<<"Enter Book ID:"<<endl;
				cin>>bookId;
				for (size_t i = 0; i < users.size(); i++)
				 {
                  User &u = users[i];
                  for (size_t j = 0; j < books.size(); j++) 
				  {
                   Book &b = books[j];
                   if (b.id == bookId)
				    {
                     if (b.isAvailable) 
					 {
                       b.isAvailable = false;
                       u.borrowedBooks.push_back(bookId);
                       cout << "Book borrowed successfully." << endl;
                     }
				 else 
				 {
                   cout << "Book already borrowed." << endl;
                 }
                 return;
                 }
             }
         }
           cout<<"Borrow failed"<<endl;
       }
			
		void returnBook() {
        int userId, bookId;
        cout << "Enter user ID:" << endl;
        cin >> userId;
        cout << "Enter Book ID:" << endl;
        cin >> bookId;
        for (size_t i = 0; i < users.size(); i++) 
	    {
        if (users[i].userId == userId) 
		 {
            vector<int>::iterator it = find(users[i].borrowedBooks.begin(),users[i].borrowedBooks.end(),bookId);
            if (it != users[i].borrowedBooks.end())
			{
                users[i].borrowedBooks.erase(it);
				 for (size_t j = 0; j < books.size(); j++) 
				 {
                    if (books[j].id == bookId)
					 {
                        books[j].isAvailable = true;  
                        cout << "Book returned successfully." << endl;
                        return;
                     }
                 }
             }
        }
    }
    cout << "Return Failed!" << endl;
}
};

int main()
{
	Library lib;
	int choice;
	do{
		cout<<"\n===== ONLINE LIBRARY MANAGEMENT SYSTEM  =====\n";
		cout<<"1. Add User:"<<endl;
		cout<<"2. Add Book:"<<endl;
		cout<<"3. Search Book:"<<endl;
		cout<<"4. Display Book:"<<endl;
		cout<<"5. Borrow Book:"<<endl;
		cout<<"6. Return Book:"<<endl;
		cout<<"0. EXIT:"<<endl;
		cout<<"enter choice:"<<endl;
		cin>>choice;
		
		switch(choice)
		{
			case 1:lib.addUser();
			break;
		    case 2:lib.addBook();
			break;
		    case 3:lib.searchBook();
			break;
		    case 4:lib.displayBooks();
			break;
		    case 5:lib.borrowBook();
			break;
		    case 6:lib.returnBook();
			break;
		    case 0:cout<<"Exit system..";
			break;
		    default: cout<<"Invalid choice:"<<endl;
		}
	}
	while(choice !=0);
	return 0;
}
