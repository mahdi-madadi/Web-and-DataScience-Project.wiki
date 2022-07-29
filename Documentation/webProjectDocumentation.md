![png](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.001.png)

PHARMACY MIS PROJECT ![png](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.002.png)DOCUMENTATION 

Mahdi Madadi & Mujtaba Haidari KU-CSI   

In the name of Allah 

Table of Contents 

0. [Introduction 	 3](#_page3_x87.00_y84.00)
   1. [Purpose 	 3](#_page3_x87.00_y105.00)
   1. [Scope of Project 	 3](#_page3_x87.00_y285.00)

[1.5. Overview of Document ....................................................................................................................... 3](#_page3_x87.00_y498.00)

[2.0. Overall Description ................................................................................................................................. 4](#_page4_x87.00_y72.00)

1. [Product Perspective: ....................................................................................................................... 4](#_page4_x87.00_y204.00)
1. [Product Functions: ................................................................................................................................ 4](#_page4_x87.00_y299.00)
1. [User Characteristics: ............................................................................................................................. 5](#_page5_x87.00_y72.00)
1. [Principle Actors: ................................................................................................................................... 5](#_page5_x87.00_y126.00)
1. [General Constraints: ............................................................................................................................. 5](#_page5_x87.00_y176.00)
0. [Requirements Specification ...................................................................................................................... 5](#_page5_x87.00_y239.00)
1. [Functional Requirements: ..................................................................................................................... 5](#_page5_x87.00_y260.00)
1. [**Login** ............................................................................................................................................. 5](#_page5_x159.00_y348.00)
1. [**Add New Medicine**....................................................................................................................... 5](#_page5_x87.00_y401.00)
1. [**Sell Medicine** ................................................................................................................................ 5](#_page5_x87.00_y454.00)
1. [**Create Report** ............................................................................................................................... 5](#_page5_x87.00_y507.00)
1. [**Save Owed Customer Information** ............................................................................................. 5](#_page5_x87.00_y560.00)
1. [**Search for Medicines** ................................................................................................................... 5](#_page5_x87.00_y631.00)
1. [**Alert if Expire Date is Close** ....................................................................................................... 5](#_page5_x87.00_y666.00)
2. [Non-Functional Requirements: ............................................................................................................. 6](#_page6_x87.00_y89.00)
1. [**Responsiveness** ............................................................................................................................. 6](#_page6_x87.00_y122.00)
1. [**Security** ......................................................................................................................................... 6](#_page6_x87.00_y175.00)
2. [**Reliability** ..................................................................................................................................... 6](#_page6_x87.00_y209.00)
2. [**Maintainability** ............................................................................................................................ 6](#_page6_x87.00_y262.00)

[**3.2.5 Extensibility**.................................................................................................................................. 6](#_page6_x87.00_y297.00)

0. [Interface Requirements: ............................................................................................................................ 6](#_page6_x87.00_y386.00)
1. [Software Interface: ............................................................................................................................... 7](#_page7_x87.00_y93.00)

[4.1 Hardware Interface: .............................................................................................................................. 7](#_page7_x87.00_y237.00)

0. [System Design Specification: ................................................................................................................... 7](#_page7_x87.00_y381.00)
1. [Class Diagram ...................................................................................................................................... 7](#_page7_x87.00_y484.00)
1. [Activity Diagram .................................................................................................................................. 9](#_page9_x87.00_y72.00)
1. [Sequence Diagram: ..............................................................................................................................10](#_page10_x87.00_y72.00)
1. [**Login Sequence diagram** ............................................................................................................10](#_page10_x87.00_y115.00)
1. [**Search Sequence diagram** ..........................................................................................................11](#_page11_x87.00_y72.00)
1. [**Sell Sequence diagram** ................................................................................................................12](#_page12_x87.00_y72.00)
1. [**Report Sequence diagram** ..........................................................................................................13](#_page13_x87.00_y72.00)
4. [Collaboration Diagram ........................................................................................................................14](#_page14_x87.00_y72.00)
5. [State Machine Diagram .......................................................................................................................15](#_page15_x87.00_y72.00)
5. [Deployment Diagram ..........................................................................................................................16](#_page16_x87.00_y91.00)
0. [Pages Introduction: ..................................................................................................................................16](#_page16_x87.00_y308.00)
1. [Login Page ...........................................................................................................................................17](#_page17_x87.00_y72.00)
1. [Home Page ..........................................................................................................................................18](#_page18_x87.00_y72.00)
1. [Add New Medicine Page .....................................................................................................................19](#_page19_x87.00_y72.00)
1. [Sell Medicine Page ..............................................................................................................................20](#_page20_x87.00_y72.00)
1. [Create Report Page ..............................................................................................................................21](#_page21_x87.00_y72.00)
6. [Owed Customer Page ..........................................................................................................................22](#_page22_x87.00_y72.00)

[6.6 Developers Page ..................................................................................................................................23](#_page23_x87.00_y72.00)

[7.0 Database Schema .....................................................................................................................................24](#_page24_x87.00_y72.00)

0. [Test (Scenario & Cases): .........................................................................................................................24](#_page24_x87.00_y434.00)

2 

1. [Test Scenario for Login Page ..............................................................................................................25](#_page25_x87.00_y72.00)
1. [Test Scenario and Test Cases for Searching. .......................................................................................25](#_page25_x87.00_y314.00)
1. [Test Scenario and Test Cases for Adding New Medicine ...................................................................26](#_page26_x87.00_y72.00)
1. [Test Scenario and Test Cases for Selling Medicine .............................................................................27](#_page27_x87.00_y72.00)
1. [Test Scenario and Test Cases for Creating Report ..............................................................................28](#_page28_x87.00_y72.00)
1. [Test Scenario and Test Cases for Owed Customer ..............................................................................28](#_page28_x87.00_y365.00)

[9.0 Mapping Code .........................................................................................................................................29](#_page29_x87.00_y72.00)

[10.0 References .............................................................................................................................................29](#_page29_x87.00_y137.00)

1 

0. **Introduction**
0. **Purpose** 

The purpose of this document is to present a detailed description of the Pharmacy MIS. It will explain the purpose and features of the system, the interfaces of the system, what the system will do, the constraints under which it must operate and how the system will react to external stimuli. This document is intended for both the stakeholders and the developers of the system and will be proposed to the owner of the pharmacy for its approval. 

2. **Scope of Project**

This software system will be a MIS for a local pharmacy. This system will be designed to facilize the management of the pharmacy by providing tools to alert for medicines which expiree's date is close, checking for medicines in inventory, and creating the income reports which would otherwise have to be performed manually and paper-based.  

**1.5. Overview of Document**

This system provides an easy solution for owner of the pharmacy to have more control over his pharmacy. He can check how many medicines are available in the inventory without going to, and he can find the medicines which will be expire soon without wasting time. Also, he can create income report without working with paper very easily. 

This proposed system can be very user friendly which using of this system does not need any knowledge of computer science.

1 

**2.0. Overall Description**

The pharmacy MIS application enables the owner of the pharmacy to add new medicines to inventory database which have bought earlier, save the information of sold medicines, search for medicine in inventory, save the information of the customer who is owed to the pharmacy, create income report, view the medicines which will be expire very soon.

1. **Product Perspective:**

This product aimed toward a person who don’t want to do paper work anymore, because it’s time consuming, hard, and risky.

2. **Product Functions:**

Pharmacy MIS should support this use case: 

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.003.jpeg)

3. **User Characteristics:**

The owner of pharmacy should be familiar with working with this system.  

4. **Principle Actors:**

There is only one principle actor the pharmacist. 

5. **General Constraints:**

An offline web and database server are needed for this system. 

0. **Requirements Specification**
   1. **Functional Requirements:** 

This section provides requirement overview of the system. Various functional modules that can be implemented by the system will be: 

1. **Login**

Pharmacist can login into system by valid user name and password. 

2. **Add New Medicine**

After pharmacist have bought the medicine from a company, he has to add them into the system database. 

3. **Sell Medicine**

When the pharmacist will have sold the medicine, he must record it in the system for later operations. 

4. **Create Report**

It means the pharmacist will create daily, monthly or annual report of pharmacy income. 

5. **Save Owed Customer Information**

Sometimes, some reliable customer doesn’t have money, so, the pharmacist may lend them, and save their records for later visiting. 

6. **Search for Medicines**

Search for medicines if exist in the pharmacy inventory. 

7. **Alert if Expire Date is Close**

The system has to alert about medicines that will be expire soon.  

2. **Non-Functional Requirements:** 
1. **Responsiveness**

This system has to be compatible both in mobile and             computer. 

2. **Security**

The system should have good security. 

2. **Reliability**

The system must be reliable, should not give the wrong information to the pharmacist. 

3. **Maintainability**

This system should be easy to maintain. 

**3.2.5 Extensibility**

The system must be extensible with new coming technologies, for example if purchasing and selling become online in this region the system should be extensible. 

0. **Interface Requirements:**

Various interface for the product could be: 

**3.2.1** Login page** 

**3.2.1** After the pharmacist has legginged there will be a home page that pharmacist can search for medicine and navigate to other pages in the system, and there will be shown a slide of medicines which expiree’s date is soon.** 

**3.2.1** there will be a page for adding new medicines into system which have input elements and a button for adding the medicine into database system.**  

**3.2.1** There will be a page for creating income report where pharmacist can choose daily, monthly or annual report and click on a button to show the result.** 

**3.2.1** There will be a page for saving information about those customers who buy medicines and not pay the price of them. 

**3.2.1** There will be a notification page where show the information of those medicines that will be expire very soon. 

1. **Software Interface:**
1. Operating system: Windows, Linux, Mac. This system is cross platform. 
1. Virtual web and database server: WAMP, XAMP, MAMP, LAMP. 
1. Any browser. 

**4.1 Hardware Interface:**

As this system is very light, so it can be run on every usual computer like:  

Processor = dual core 

Ram = 2GB 

Hard = 320GB 

NIC = for each party 

0. **System Design Specification:**

I will represent my system in graphical form via Class, Activity, Sequence, Collaboration, State Machin, Deployment and Profile diagrams. 

1. **Class Diagram**

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.004.jpeg)

2. **Activity Diagram**

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.005.jpeg)

3. **Sequence Diagram:**
1. **Login Sequence diagram**

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.006.jpeg)

2. **Search Sequence diagram**

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.007.jpeg)

3. **Sell Sequence diagram**

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.008.jpeg)

4. **Report Sequence diagram**

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.009.jpeg)

4. **Collaboration Diagram**

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.010.jpeg)

5. **State Machine Diagram**

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.011.jpeg)

6. **Deployment Diagram**

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.012.jpeg)

0. **Pages Introduction:** 

Below is a brief introduction about each page in the Pharmacy\_MIS application. 

1. **Login Page**

This is the first page of the application, without login no one can access to functionality of the system without entering a correct username and password. Also, many validation functions applied for input fields in this page. 

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.013.jpeg)

2. **Home Page**

Once the client entered correct username and password, home page will open to use. In this page client can search medicine and also there is a table which shows information about medicne. Also, from here client can go to other pages through the menubar. 

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.014.jpeg)

3. **Add New Medicine Page**

In this page client can add the information of the new medicine into the system. Online purchasing doesn’t work in the region that this pharmacy is located, so first client purchase medicine from market then add them to the system. 

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.015.jpeg)

4. **Sell Medicine Page**

This page is for recording the information about medicine which client sell them daily. It means each medicine which sold, client must save its information in the system trought this page. 

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.016.jpeg)

5. **Create Report Page**

Client can create monthly financial report through this page. User select a date and the system calculate the *total sale income, lended to customer, lost due to expiration* and *net benefit* for selected month, and show them in the table. 

Also here is a table which show the *generic name, commercial name, expire date* and *amount* of the medicine which will become expire soon. According to the number of short term medicine a notification number will appear in the report menu button, and it will encrease if more medicine have expire date less than 2 months. 

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.017.jpeg)

6. **Owed Customer Page**

In this page client can see only those customers who is owed to the pharmacy, also client can add if a new customer become owed to the pharmacy. 

There is not much information about the customers especially the address because the pharmacist won’t lend medicine to anyone. He will lend only to person who is relative and trust them for that only the phone number is enough. It was one of the client orders. 

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.018.jpeg)

**6.6 Developers Page**

This page is a short autobiography about developers of this system. 

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.019.jpeg)

**7.0 Database Schema**

![jpeg](Aspose.Words.a9cc72ff-433b-457e-b702-898dc80599aa.020.jpeg)

**Figure 1. Database Relational Model Exported from PhpMyAdmin.** 

0. **Test (Scenario & Cases):**

Below are test scenario and test cases for testing the project whether function correctly or not. 

1. **Test Scenario for Login Page**



|**Test Case#** |**Test Case Descriptio n** |**Test Steps** |**Test Data** |**Expected Result** |**Actual Result** |**Pass/Fail** |
| :- | - | - | - | :- | - | - |
|1 |Check customer login with valid data |<p>1. *Type in URL Pharmacy\_MIS /login.php* </p><p>2. Enter username </p><p>3. Enter password </p><p>4. Click LOGIN button. </p>|Username = Mahdi1999 Password = Mahdi$72000M adadi |User must login into the applicatio n. |As expected |Pass |
|2 |Check customer login with invalid data |<p>1. *Type in URL Pharmacy\_MIS /login.php* </p><p>2. Enter username </p><p>3. Enter password </p><p>4. Click LOGIN button. </p>|Username = Mujtaba123 Password = Mujtaba99 |User must not login into the applicatio n. |As expected |Pass |
2. **Test Scenario and Test Cases for Searching.**



|**Test Case#** |**Test Case Description** |**Test Steps** |**Test Data** |**Expected Result** |**Actual Result** |**Pass/Fa il** |
| - | :- | - | - | :- | - | :- |
|1 |Search a medicine which is in the stock |<p>1. Go to search bar on top left </p><p>2. Enter the generic name of the medicine </p><p>3. See the result </p>|M\_Name = Ceftriaxone |Informatio n about the medicine must be shown on the view |As expected |Pass |
|2 |Search a medicine which is not in the stock Or system |<p>1. Go to search bar on top left </p><p>2. Enter the generic name of the medicine </p><p>3. See the result </p>|M\_Name = Alcohol |View must be empty |As expected |Pass |
3. **Test Scenario and Test Cases for Adding New Medicine**



|**Test Case#** |**Test Case Descriptio n** |**Test Steps** |**Test Data** |**Expected Result** |**Actual Result** |**Pass/Fail** |
| :- | - | - | - | :- | - | - |
|1 |Test adding new medicine in the system |<p>1. From home page click on ADD NEW MEDICINE menu button </p><p>2. Fill the input fields </p><p>3. Click the “Add to Inventory” button </p>|<p>Generic name = Paracetamol </p><p>Commercial name = Panadol </p><p>Expire date = 2023-02-22 </p><p>Amount = 100 </p><p>Purchase price </p><p>- 13 </p><p>Retail price = 20 </p><p>Category = Tablet </p>|Medicine must be added to the system by showing a success message. |As expected |Pass |
|2 |Test with empty field |<p>1. From home page click on ADD NEW MEDICINE menu button </p><p>2. Click the “Add to Inventory” button without filling the inputs </p>|Let all fields empty |System must show you an alert message. |As expected |Pass |
4. **Test Scenario and Test Cases for Selling Medicine**



|**Test Case#** |**Test Case Descriptio n** |**Test Steps** |**Test Data** |**Expected Result** |**Actual Result** |**Pass/Fail** |
| :- | - | - | - | :- | - | - |
|1 |Check selling medicine if you have enough in your stock |<p>1. From home page click on SELL MEDICINE menu button </p><p>2. Fill all the input fields </p><p>3. Click on Save button </p><p>4. There is also a simple calculator you can use before submitting </p>|<p>Generic name = Ceftriaxone </p><p>Commercial name = Novosive </p><p>Category = Vial Amount = 3 Price = 150 </p>|Record must save for sold medicine in the database, and the system must show a success message |As expected |Pass |
|2 |Check selling medicine if you don’t have at all/enough in your stock |<p>1. From home page click on SELL MEDICINE menu button </p><p>2. Fill all the input fields </p><p>3. Click on Save button </p><p>4. There is also a simple calculator you can use before submitting </p>|<p>Generic name = Prixicom </p><p>Commercial name = Peram </p><p>Category = Tablet </p><p>Amount = 50 Price = 20 </p>|Medicine must not be sold, and system must show a message |As expected |Pass |
5. **Test Scenario and Test Cases for Creating Report**



|**Test Case#** |**Test Case Descriptio n** |**Test Steps** |**Test Data** |**Expected Result** |**Actual Result** |**Pass/Fail** |
| :- | - | - | - | :- | - | - |
|1 |Checking the report with choosing date |<p>1. From home page click on REPORT menu button </p><p>2. Select a date  </p><p>3. Click on Show Report button </p>|Date = 2022-07- 07 |A detailed table must be shown about financial report for desired month |As expected |Pass |
|2 |Checking report without choosing a date |<p>1. From home page click on REPORT menu button </p><p>2. Click on Show Report button without selecting a date </p>|Let the date input field be empty |An alert message must appear at the bottom of the page to choose a date |As expected |Pass |
6. **Test Scenario and Test Cases for Owed Customer**



|**Test Case#** |**Test Case Descriptio n** |**Test Steps** |**Test Data** |**Expected Result** |**Actual Result** |**Pass/Fail** |
| :- | - | - | - | :- | - | - |
|1 |Checking the adding new owed customer with data |<p>1. From home page click on OWED CUSTOMER menu button </p><p>2. Fill all the input fields </p><p>3. Click on Save button </p>|<p>Name = Ahmad </p><p>Father name = Rashid </p><p>Phone number = 0765334252 </p><p>Debt Amount = 3000 </p>|Data must be added to the database, and become visible in the table next to it. |As expected |Pass |
|2 |Checking the adding new owed customer without data |<p>1. From home page click on OWED CUSTOMER menu button </p><p>2. Click on Save button without entering into input fields </p>|Let all input fields empty |For each empty input field system must show a message which is empty |As expected |Pass |
**9.0 Mapping Code** 

All codes are available in the bellow link: [https://github.com/mahdi-madadi/Web-and-DataScience-Project/tree/master ](https://github.com/mahdi-madadi/Web-and-DataScience-Project/tree/master)

**10.0 References**

- Object-oriented software engineering Using UML, Patterns, and Java. 
- W3Shools.com 
- Stack overflow.com 
- Software Engineering A practitioner’s approaches.  
- UML.org 
- Lucidchart.com 
29 
