<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Student Profile</title>
    <style>
        body {
            font-family: 'Segoe UI', sans-serif;
            background-color: #f4f6f8;
            margin: 0;
            padding: 20px;
            color: #333;
        }

        .container {
            max-width: 800px;
            margin: auto;
            background-color: #ffffff;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0,0,0,0.1);
        }

        h1 {
            text-align: center;
            color: #2c3e50;
        }

        img {
            display: block;
            margin: 20px auto;
            border-radius: 50%;
            border: 4px solid #3498db;
            width: 200px;
            height: 200px;
            object-fit: cover;
        }

        h2 {
            color: #2980b9;
            border-bottom: 2px solid #ecf0f1;
            padding-bottom: 5px;
        }

        p {
            font-size: 16px;
            margin: 5px 0;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }

        th, td {
            border: 1px solid #bdc3c7;
            padding: 10px;
            text-align: center;
        }

        th {
            background-color: #3498db;
            color: white;
        }

        tr:nth-child(even) {
            background-color: #ecf0f1;
        }

        ul {
            list-style-type: square;
            padding-left: 20px;
        }

        li {
            font-size: 16px;
            margin: 5px 0;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Student Profile</h1>

        <!-- Replace with a valid image path or URL -->
        <img src="jass.jpg" alt="Student Photo">

        <h2>Personal Information</h2>
        <p><strong>Name:</strong> Jaskaranpreet Singh</p>
        <p><strong>Roll Number:</strong> 241080</p>
        <p><strong>University Roll Number:</strong> 2414287</p>
        <p><strong>Course:</strong> B.Tech CSE</p>
        <p><strong>Email:</strong> waliajaskaran519@gmail.com</p>

        <h2>Education</h2>
        <table>
            <tr>
                <th>Class</th>
                <th>School/College</th>
                <th>Year</th>
                <th>Percentage</th>
            </tr>
            <tr>
                <td>10th</td>
                <td>St. Soldier Smart School</td>
                <td>2022</td>
                <td>90%</td>
            </tr>
            <tr>
                <td>12th</td>
                <td>Akal Academy</td>
                <td>2024</td>
                <td>95%</td>
            </tr>
        </table>

        <h2>Skills</h2>
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>C</li>
            <li>C++</li>
        </ul>
    </div>

</body>
</html>
