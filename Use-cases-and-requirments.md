* # **USE CASE**
  * uses cases list:
    1. Input two initial number.
    2. Get next Fibonacci result.
    3. Get previous Fibonacci result.
  * Non-functional requirements:
    * This application must be interesting and attractive to students.
    * This application must be easy-to-use and user-friendly.
    * This application should response user's action fast.
    * User can operate this application base on their operation habit.

|Use Case ID  |	A|
| ------------- | ------------- |
|Use Case Name	|Input two initial number|
|Participating Actors|	User|
|Goal|	Allow user to input two initial number|
|Trigger	|The first page of application or click the “CLEAR” button|
|Preconditions	|User does not have initial number ready|
|Post-condition	|Cards image displayed on screen with the third Fibonacci number|
|Basic Flow	|1.	User enters the first page of application or click the “CLEAR” button|
||2.	User enter two initial number |
||3.	Click "GO" button |
||4.	Start Generate and display result|
|Related Use Cases	|D|
|Exceptions	|3. If user enters anything other than number|
||3.1 System displays an error|
||3.2 Return to step 2|
| | |
||4. If participant types nothing in title input box |
||4.1 System displays an error|
||4.2 Return to step 2|


|Use Case ID  |	B|
| ------------- | ------------- |
|Use Case Name	|Get next Fibonacci result|
|Participating Actors|	User|
|Goal|	Allow user get next Fibonacci result and display them on screen |
|Trigger	|Click "NEST" button |
|Preconditions	|User have initial number ready|
|Post-condition	|Cards image displayed on screen with the next Fibonacci number|
|Basic Flow	|1.	User click NEXT button|
||2.	The next Fibonacci number displayed on screen |
|Related Use Cases	|A|
|Exceptions	|NONE|

|Use Case ID  |	C|
| ------------- | ------------- |
|Use Case Name	|Get previous Fibonacci result|
|Participating Actors|	User|
|Goal|	Allow user to get previous Fibonacci result and display them on screen |
|Trigger	|Click "PREVIOUS" button |
|Preconditions	|User have initial number ready|
|Post-condition	|Cards image displayed on screen with the previous Fibonacci number|
|Basic Flow	|1.	User click PREVIOUS button|
||2.	The PREVIOUS Fibonacci number displayed on screen |
|Related Use Cases	|A|
|Exceptions	|3. If it is the leftmost Fibonacci sequence number |
||3.1 System displays an error|
||3.2 Return to step 1|