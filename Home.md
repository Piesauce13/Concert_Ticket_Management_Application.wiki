# **🎟️Dontrey Concert Ticket Management Application🎵**

## ⚙️Prerequisites
Before you begin, ensure you have the following software installed on your machine:

### Applications
* Python 3.x
* MySQL Server
* MySQL Workbench

### Packages
* `pip install pathlib`
* `pip install pymysql`
* `pip install re`
* `pip install tkinter`
* `pip install PIL`

### Others
The GUI uses Poppins Font Family

## 🖥️Setup Instructions
### 1. 📂Download Application
* Download the zip file from this repository and extract it
* Right click and open the extracted folder with pycharm or visual studio
* Configure the environment

### 2. 🔑Configure Database Credentials
First, update the credentials in the credentials.py file.

* Open the credentials.py file.
* Locate the get_creds function and update it with your MySQL database password
* Locate the get_admin_pw function and set your admin account password
* Locate the get_staff_pw function and set your staff account password

```
def get_creds():
    return "Enter Your MYSQL Password Here"

def get_admin_pw():
    return "Enter Your Admin Password Here"

def get_staff_pw():
    return "Enter Your Staff Password Here"
```

### 3. 📄Create the Database and Tables
Next, use MySQL Workbench to set up the database and tables required for the project.

* Open MySQL Workbench and connect to your MySQL Server.
* Copy and paste the following SQL commands into a new SQL script:
```
create database csa;
use csa;

CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY AUTO_INCREMENT,
    CustomerName VARCHAR(50),
    PhoneNumber VARCHAR(15),
    Concert VARCHAR(50),
    ConcertDate DATE,
    Section VARCHAR(50),
    cost float
);

CREATE TABLE concerts (
    Concert VARCHAR(50),
    ConcertDate DATE,
    ConcertSection VARCHAR(20),
    SectionAvailableSeats INT,
    Price float
);

CREATE TABLE membership (
    memberID INT PRIMARY KEY AUTO_INCREMENT,
    memberName VARCHAR(50),
    memberPhoneNumber VARCHAR(15)
);
```
* Run the script to create the csa database and its tables.

### 4. 🔍Add Concerts
* Locate the main.py file and run it
* Log in as admin to add concerts to database
* The maximum concerts that can be added is 3, and each concert can have up to 3 dates each
* Enter concert name and date
* Then upload a concert poster through the concert1 button that will be displayed with the first concert name added
* Thus uploading through the concert2 and concert3 poster will correspond with the next two concerts as well

## 🚀Usage and Features
Once the application is running, you can start using it to manage concerts and tickets.
* Set up admin and staff accounts

### As admin:
* Add and Remove concert
* Upload Concert Poster

### As staff:
* Make ticket purchase by selecting concert name, concert date, seat section, fill in customer name and phone number, and save receipt ticket
* Register membership for customers that will get 10% discount for purchase
* Search for past ticket receipts

## ✍️Contribution
* The GUI of this code is generated from Figma using Tkinter-Designer : https://github.com/ParthJadhav/Tkinter-Designer.git

**If you encounter any issues or have any questions, feel free to open an issue in the repository.**

**Happy coding!**

# **Documentation**

## **1. Title** 
Dontrey Concert Ticket Management Application

## **2. Issue**
* This project started from a scenario where a small concert venue called Dontrey Concert Hall wanted to transition ticket management from paper records to a computer-based solution. 
* Because of the small customer size and technical limits, they could not afford an online ticket booking service. 
* Thus, they decided to create their own offline application with an easy and convenient GUI to streamline counter ticket purchase or phone and message-based bookings. 
* This application can be modified to fit other concert halls as well.

## **3. Current progress (PDLC)**

### 1. Analyzing
carefully planned out the limitation and characteristics of the scenario and what features are needed to make a functioning concert ticket management system.

### 2. Designing
designed user-friendly interface of each page through Figma and used Tkinter-Designer to convert the GUI to python code. This also come with setbacks to conform with its requirements.

### 3. Coding
* write functions to manage and navigate tkinter canvases
* modifying the tkinter code
* creating functions for the different features that are called when each button is pressed
* using try and except for error handling, especially when fetching and inputting data between database

### 4. Debugging
run the application and test out scenarios where error occur and fix it. Mostly problems with data transfer or syntax and functions mistakes

### 5. Testing
test it out by downloading from git-hub on another desktop to test out the features and it all worked great.

## 4. Project Functions/Features 
The project includes 4 files:
1. Main.py: Run to use the application. It includes setting up the tkinter window and display the first page.
2. Credentials.py: functions to store passwords to mysql database and admin/staff accounts so other users can easily personalize.
3. Navigation.py: functions to switch between canvases
4. Pages.py: Include all the functions that describe all the features in each page. Each page is represented with a function that then include its tkinter GUI code and functions that dictates what will happen when each button is clicked.
  
Once the application is open, users can log in as admin or staff which have different functionality

### As admin
* Add and Remove concerts (name and date) from the database
* Upload Concert Poster

### As staff
* Make ticket purchase by selecting concert name, concert date, seat section, fill in customer name and phone number, and save receipt ticket
* Register membership for customers that will get 10% discount for purchase
* Search for past ticket receipts

## 5. Expected No. of Pages
* Start page 
* Login page
* Staff homepage
* Admin page
* Concert date page
* Seat section page
* Customer details page
* Ticket receipt page
* Member registration page
* Search past tickets page

## 6. Database applied 
Uses mysql server and workbench to manage records in three tables (Customers, Concerts, Membership)

## 7. Project:

GitHub Download: 

Zip file:

Slide Presentation:


