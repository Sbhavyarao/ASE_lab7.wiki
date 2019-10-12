# Objective:
 The main objective of this application is to perform customer CRUD operations using MEAN Stack.

# Prerequisites:
1. WebStorm IDE
2. Node
3. Expressjs
4. Angular
5. MongoDB.

# MongoDB Setup:
1. Created MongoDB atlas account in [https://cloud.mongodb.com.](https://cloud.mongodb.com.)
2. Followed below steps to create database, collections. <br>
3. Logged into MongoDB 

![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/1.PNG)

4. Opened the Cluster

![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/2.PNG)

5. Choose the connection method

![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/3.PNG)

![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/4.PNG)

6. Created Database 

![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/5.PNG)

# Implementation:

1) Created customer details, create customer, customer components.
2) Configured routing modules in app.routing.modules.ts.
3) UI code was written in for customer details, create customer, customer components.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/6.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/7.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/8.PNG)

4) Created API service written CRUD functions.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/9.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/10.PNG)

5) Created CRUD functions in ts files.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/11.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/12.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/13.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/14.PNG)

6) Created www file in bin folder, added code to connect to port 3000.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/15.PNG)

7) Connected MongoDB database with our application. For that, we have an app.js file and added the path to connect to MongoDB.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/16.PNG)

8) Created Routes in customer.js file.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/17.PNG)

# Sample Output:
1) By default, the total number of customers are displayed.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/18.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/19.PNG)

2) Added form validations for add customer form.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/20.PNG)

3) Too add a customer.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/21.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/22.PNG)

* Added success messages for add customer operation
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/23.PNG)

* Data is stored in MongoDB database.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/24.PNG)

4) To update or delete customer data user has to click on the table row, which will navigate to the customer details page.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/25.PNG)

* Now on click of edit, all the fields will be enabled user can update the data.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/26.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/27.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/28.PNG)

5) For Deleting a customer user has to navigate to the customer details page by clicking on the customer data row.
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/29.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/30.PNG)
![](https://github.com/Sbhavyarao/ASE_lab7/blob/master/Screenshots/31.PNG)

# Conclusion:
• We analyzed the given source code for this assignment. Created MongoDB account and performed CRUD operations on customer data. We got an idea on how a MEAN stack application flow works.