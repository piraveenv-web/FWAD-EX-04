# Ex04 Time Table
## Date: 19-12-2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM



 
    <html>
    <head>
    <title>Semester Timetable</title>

    <style>
        body {
            font-family: Arial;
            background-color: #f0f0f0;
            text-align: center;
        }

        h1 {
            color: darkblue;
        }

        table {
            width: 90%;
            margin: auto;
            border-collapse: collapse;
            background-color: white;
        }

        th, td {
            border: 1px solid black;
            padding: 15px;
        }

        th {
            background-color: navy;
            color: white;
        }

        td {
            background-color: lightblue;
        }

        .mentor {
            background-color: lightgreen;
        }

        .free {
            background-color: white;
        }
    </style>
    </head>

     <body>

    <h1>MY SEMESTER TIMETABLE</h1>

    <table>
        <tr>
            <th>Day</th>
            <th>8:00-9:30</th>
            <th>9:45-11:15</th>
            <th>11:30-12:15</th>
            <th>1:15-2:45</th>
            <th>3:00-4:30</th>
        </tr>

        <tr>
            <th>Monday</th>
            <td>SNM</td>
            <td class="free">-</td>
            <td class="mentor">Mentor Meet</td>
            <td class="free">-</td>
            <td>Python</td>
        </tr>

        <tr>
            <th>Tuesday</th>
            <td>Python</td>
            <td class="free">-</td>
            <td class="mentor">Mentor Meet</td>
            <td>FWAD</td>
            <td>EDM</td>
        </tr>

        <tr>
            <th>Wednesday</th>
            <td>SNM</td>
            <td class="free">-</td>
            <td class="mentor">Mentor Meet</td>
            <td>Python</td>
            <td>FWAD</td>
        </tr>

        <tr>
            <th>Thursday</th>
            <td>Communicative English</td>
            <td class="free">-</td>
            <td class="mentor">Mentor Meet</td>
            <td>FWAD</td>
            <td class="free">-</td>
        </tr>

        <tr>
            <th>Friday</th>
            <td class="free">-</td>
            <td class="free">-</td>
            <td class="mentor">Mentor Meet</td>
            <td class="free">-</td>
            <td>BEEE</td>
        </tr>

        <tr>
            <th>Saturday</th>
            <td class="free">-</td>
            <td>EDM</td>
            <td class="mentor">Mentor Meet</td>
            <td>Communicative English</td>
            <td class="free">-</td>
        </tr>

    </table>

    </body>
    </html>


## OUTPUT
<img width="1906" height="878" alt="Screenshot 2026-12-09 115816" src="https://github.com/user-attachments/assets/a7349280-403c-4904-a194-9197da38c3a9" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
