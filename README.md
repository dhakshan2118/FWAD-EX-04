EX-04 Slot Time Table using CSS and HTML

AIM

To write a html webpage page to display your slot timetable.

ALGORITHM

STEP 1
Create a Django-admin Interface.

STEP 2
Create an App inside the Django project.

STEP 2
Create a static folder uder the created App and insert HTML code.

STEP 3
Create a simple table using <table> tag in html with the relevant attributes.

STEP 4
Add rows using table row tag.

STEP 5
Add your course schedule using table tag.

STEP 6
Execute the program using runserver command.

PROGRAM
```
<html>
<head>
    <title>Timetable</title>
</head>
<body bgcolor="pink">

    <h1 align="center"><b>FIRST SEMESTER TIMETABLE</b></h1>
    <h3 align="center"><b>dhakshan REF NO: 26001064</b></h3>

    <table border="9" cellspacing="5" cellpadding="12" align="center">

        <tr bgcolor="orange" align="center">
            <th bgcolor="yellow">Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr align="center">
            <td bgcolor="red">8:00-9:30</td>
            <td>CA</td>
            <td>Free</td>
            <td>FWAD</td>
            <td>ENG</td>
            <td>EDM</td>
            <td>PYT</td>
        </tr>

        <tr align="center">
            <td bgcolor="red">9:45-11:15</td>
            <td>FWAD</td>
            <td>PYT</td>
            <td>Free</td>
            <td>PYT</td>
            <td>Free</td>
            <td>CA</td>
        </tr>

        <tr align="center">
            <td bgcolor="red">11:30-12:15</td>
            <td colspan="6">MENTOR MEET</td>
        </tr>

        <tr align="center">
            <td bgcolor="red">12:15-1:00</td>
            <td>Free</td>
            <td colspan="5">LUNCH</td>
        </tr>

        <tr align="center">
            <td bgcolor="red">1:15-2:45</td>
            <td>Free</td>
            <td>FWAD</td>
            <td>Free</td>
            <td>EDM</td>
            <td>Free</td>
            <td>ENG</td>
        </tr>

        <tr align="center">
            <td bgcolor="red">3:00-4:30</td>
            <td colspan="2">Free</td>
            <td>EMPD</td>
            <td>EMPD</td>
            <td colspan="2">Free</td>
        </tr>

    </table>

    <br><br>

    <table border="7" cellspacing="4" cellpadding="10" align="center">

        <tr bgcolor="green" align="center">
            <th>S.No</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr align="center">
            <td>1.</td>
            <td>19AI301</td>
            <td>Python Programming (PYT)</td>
        </tr>

        <tr align="center">
            <td>2.</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>

        <tr align="center">
            <td>3.</td>
            <td>19CS305</td>
            <td>Computer Architecture (CA)</td>
        </tr>

        <tr align="center">
            <td>4.</td>
            <td>19AI303</td>
            <td>Engineering Mechanics and Product Development (EMPD)</td>
        </tr>

        <tr align="center">
            <td>5.</td>
            <td>19AI302</td>
            <td>Engineering Design and Modelling (EDM)</td>
        </tr>

        <tr align="center">
            <td>6.</td>
            <td>19EN101</td>
            <td>Communication English</td>
        </tr>

    </table>

</body>
</html>

```
OUTPUT
<img width="970" height="1024" alt="image" src="https://github.com/user-attachments/assets/096b22c0-afed-4ab8-93a4-5c327548ae87" />






RESULT

The program for creating slot timetable using basic HTML tags is executed successfully.


