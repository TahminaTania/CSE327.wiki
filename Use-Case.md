[Project Use Case & Diagram Download](https://github.com/TahminaTania/CSE327/blob/master/Project%20use%20case.docx) <br/><br/>


* **Use Case Name:** Search Availability <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Actor:** User <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Description :** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1)Enter the name of the book, published year and author 
&nbsp;&nbsp;&nbsp;&nbsp;2)if these three criteria matches 
&nbsp;&nbsp;&nbsp;&nbsp;3)Book displayed in table
&nbsp;&nbsp;&nbsp;&nbsp;4)The user can choose book to proceed 
</pre>

&nbsp;&nbsp;&nbsp;&nbsp;**Exception:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1)No database Connection
&nbsp;&nbsp;&nbsp;&nbsp;2) Required Page not found
</pre>

&nbsp;&nbsp;&nbsp;&nbsp;**Pre condition:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1)Enter valid book name
</pre>

&nbsp;&nbsp;&nbsp;&nbsp;**Post Condition:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1)Successful- Display the Book in table
&nbsp;&nbsp;&nbsp;&nbsp;2)Unsuccessful- Displays  a message saying not available
&nbsp;&nbsp;&nbsp;&nbsp;3)Exception - Stay in same page
</pre>


<br/><br/>


* **Use Case Name:** Request Book <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Actor:** User <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Description :** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;      1)Enter the name of the book, published year and author 
&nbsp;&nbsp;&nbsp;&nbsp;      2)The names are searched on database if it exists
&nbsp;&nbsp;&nbsp;&nbsp;      3)If not request data is added on database
</pre>

&nbsp;&nbsp;&nbsp;&nbsp;**Exception**: <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1)NO database Connection
&nbsp;&nbsp;&nbsp;&nbsp;2) Required Page not found
</pre>

&nbsp;&nbsp;&nbsp;&nbsp;**Pre condition:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1)	Enter valid book name
</pre>

&nbsp;&nbsp;&nbsp;&nbsp;**Post Condition:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1)Successful- Message displaying book successfully stored
&nbsp;&nbsp;&nbsp;&nbsp;2)Unsuccessful- Error message
&nbsp;&nbsp;&nbsp;&nbsp;3)Exception - Stay in same page
</pre>



<br/><br/>



* **Use Case Name:** Check Out <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Actor:** User <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Description :** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;      1)After selecting the book check out form with billing form
&nbsp;&nbsp;&nbsp;&nbsp;      2)After confirming the page logs out
</pre>

&nbsp;&nbsp;&nbsp;&nbsp;**Exception:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1)No database Connection
&nbsp;&nbsp;&nbsp;&nbsp;2) Required Page not found
</pre>

&nbsp;&nbsp;&nbsp;&nbsp;**Pre condition:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;2)	Enter valid book name
</pre>

&nbsp;&nbsp;&nbsp;&nbsp;**Post Condition:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1)Successful- Message displaying successful and logging out the user
&nbsp;&nbsp;&nbsp;&nbsp;2)Unsuccessful- Error message
&nbsp;&nbsp;&nbsp;&nbsp;3)Exception - Stay in same page
</pre>



<br/><br/>



* **RESERVE BOOK :** <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Level-** user goal level. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Actor-** student , faculty member <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Pre- condition -** User should be Registered <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Post-condition-** User has Reserved the book <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Main success Scenario-** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1.	User visit the website to access the system.
&nbsp;&nbsp;&nbsp;&nbsp;2.	User enters log in information amd sign in.
&nbsp;&nbsp;&nbsp;&nbsp;3.	User Search for specific book.
&nbsp;&nbsp;&nbsp;&nbsp;4.	User Found the book, Click the Reservation button.
&nbsp;&nbsp;&nbsp;&nbsp;5.	System ask for ID, User give it.
&nbsp;&nbsp;&nbsp;&nbsp;6.	Book has been reserved for the ID number.
</pre>
&nbsp;&nbsp;&nbsp;&nbsp;**Special Requirement-** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1.	Maximum Response time will be 2min.
&nbsp;&nbsp;&nbsp;&nbsp;2.	System cam support Bangla, English and Urdu.
</pre>
&nbsp;&nbsp;&nbsp;&nbsp;**Open Issues-**    Books can be reserved for only 24 hours. <br/>



<br/><br/>


* **RETURN BOOK :** <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Level-** User goal level. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Actor-** Students, Faculty member. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Pre-condition-** Books have been issued to the User. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Post-condition-** User has reserved the Book. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Main Success Scenario-** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1.   User Visits the library to return the book.
&nbsp;&nbsp;&nbsp;&nbsp;2.   User gives library card and the book to the Librarian.
&nbsp;&nbsp;&nbsp;&nbsp;3.   Librarian check if the book return on time.
&nbsp;&nbsp;&nbsp;&nbsp;4.   Librarian will update Book information.
&nbsp;&nbsp;&nbsp;&nbsp;5.   Administator will update online book Status.                                                                                 
</pre>
&nbsp;&nbsp;&nbsp;&nbsp;**Special Requirement**-  <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;1.	 Printed fine slip must be generated.
</pre>
&nbsp;&nbsp;&nbsp;&nbsp;**Open Issues-**   If the User don’t fill the fine within one week,the fine will be Doubled every month.



<br/><br/>
  

* **Use Case Name:** Real Time Assistant <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Actor:** User <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Scenario:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;                       1. Pop-up a dialogue box when user writes something in search box.
&nbsp;&nbsp;&nbsp;&nbsp;                       2. Pop-up some common problems 
&nbsp;&nbsp;&nbsp;&nbsp;                       3. User clicks one of those 
&nbsp;&nbsp;&nbsp;&nbsp;                       4. Related solution pops up
</pre>
&nbsp;&nbsp;&nbsp;&nbsp;**Exception:**  <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;                       1. No database connection.
&nbsp;&nbsp;&nbsp;&nbsp;                       2. Unable to track user activities
</pre>
&nbsp;&nbsp;&nbsp;&nbsp;**Pre-condition:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;                       1. User have to stay in search page
</pre>
&nbsp;&nbsp;&nbsp;&nbsp;**Post-condition:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;                       1. User interacts with the system 
&nbsp;&nbsp;&nbsp;&nbsp;                      2. Solves any difficulty interacting with the system    
</pre>



<br/><br/>


* **Use Case Name:** Notify User Weekly Update  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Actor:**  Admin <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Scenario:**  <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;                       1. Admin logs in to a console.
&nbsp;&nbsp;&nbsp;&nbsp;                       2. Writes the updates 
&nbsp;&nbsp;&nbsp;&nbsp;                       3. Send to all users via email
</pre>
&nbsp;&nbsp;&nbsp;&nbsp;**Exception:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;                       1. No database connection
&nbsp;&nbsp;&nbsp;&nbsp;                      2. Can’t access & process database records
&nbsp;&nbsp;&nbsp;&nbsp;                       3. Email isn’t valid
</pre>
&nbsp;&nbsp;&nbsp;&nbsp;**Pre-condition:** <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;                       1. User’s email must be saved in right format
&nbsp;&nbsp;&nbsp;&nbsp;                       2. Email must be valid
</pre>
&nbsp;&nbsp;&nbsp;&nbsp;**Post-condition**:  <br/>
<pre>
&nbsp;&nbsp;&nbsp;&nbsp;                       1. User receives an  email
&nbsp;&nbsp;&nbsp;&nbsp;                       2. User also receives a link directed to webpage.   
</pre>     




![](https://github.com/TahminaTania/CSE327/blob/master/use-case-diagram.png)

 


