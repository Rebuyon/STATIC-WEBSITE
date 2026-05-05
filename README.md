#START
<!DOCTYPE html>
<html>
<head>
    <title>PLANIFY</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Indie+Flower&display=swap" rel="stylesheet">
</head>
<body>

<div class="container3">
    <h1>PLANIFY</h1>
    <h3>Plan Better, Do Better</h3>
    </div>
    <div class="menu">
        <a href="Main.html"><button class="start1">START</button></a>
    </div>
</div>
</body>
</html>


# Main

<!DOCTYPE html>
<html>
<head>
    <title>PLANIFY</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Indie+Flower&display=swap" rel="stylesheet">
</head>
<body>

<div class="container1"> 
    <marquee class="mard" behavior="scroll" direction="left" scrollamount="5" >
        PLANIFY: PLAN BETTER, DO BETTER!
    </marquee>
    <div class="htext1">
        <h2>Let's start your plan with a TO-DO List!</h2>
    </div>
    <div class="menu">
        <a href="AddTask.html"><button class="add"> 📚 Add Task</button></a>
        <a href="viewtask.html"><button class="view"> 📖 View Assignment(s)</button></a>
        <a href="edit.html"><button class="edit">✍🏻/🗑️ Edit/Remove Task(s)</button></a>
        <a href="markprogress.html"><button class="mark">📌 Mark Task Progress</button></a>
    </div>
        <a href="Start.html"><button class="exit">Exit</button>
</div>
</body>
</html>

#ADD TASK

<!DOCTYPE html>
<html>
<head>
    <title>Add Task</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Indie+Flower&display=swap" rel="stylesheet">
</head>
<body>

<div class="container">
    <h2>Add Task</h2>

    <input type="text" placeholder="Enter task name">
    <input type="number" placeholder="Enter minutes">

    <select>
        <option>NOT STARTED</option>
        <option>ON-GOING</option>
    </select>

    <button>Add Task</button>

    <br><br>
    <a href="Main.html">⬅ Back to Menu</a>
</div>

</body>
</html>

#View Task

<!DOCTYPE html>
<html>
<head>
    <title>View Tasks</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Indie+Flower&display=swap" rel="stylesheet">
</head>
<body>

<div class="container">
    <h2>Assignment(s)</h2>

    <table>
        <tr>
            <th>Task</th>
            <th>Minutes</th>
            <th>Progress</th>
        </tr>
        <tr>
            <td>Read a book</td>
            <td>30</td>
            <td>ON-GOING</td>
        </tr>
        <tr>
            <td>Stretching</td>
            <td>20</td>
            <td>NOT STARTED</td>
        </tr>
    </table>

    <br>
    <a href="Main.html">⬅ Back to Menu</a>
</div>

</body>
</html>

#Mark Progress

<!DOCTYPE html>
<html>
<head>
    <title>Mark Progress</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Indie+Flower&display=swap" rel="stylesheet">
</head>
<body>

<div class="container">
    <h2>Mark Task Progress</h2>

    <table>
        <tr>
            <th>Task</th>
            <th>Minutes</th>
            <th>Progress</th>
        </tr>
        <tr>
            <td>Read a book</td>
            <td>30</td>
            <td><select>
                <option>NOT STARTED</option>
                <option>ON-GOING</option>
                <option>DONE</option>
            </select></td>
        </tr>
        
        <tr>
            <td>Read a book</td>
            <td>30</td>
            <td><select>
                <option>NOT STARTED</option>
                <option>ON-GOING</option>
                <option>DONE</option>
            </select></td>
        </tr>

    </table>
    <br>
    <a href="Main.html">⬅ Back to Menu</a>
</div>

</body>
</html>


#CSS STYLE

body {
    font-family: 'Indie Flower', cursive;
    background-color: #f4f6f8;
    text-align: center;
    background-image: url('Planify.jpg');
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
.container {
    background: rgba(255, 255, 255, 0.7);
    padding: 5px;
    margin: 0px auto;
    width: 400px;
    border-radius: 80px;
    box-shadow: 0px 0px 10px gray;
}
.container3 {
    background: rgba(255, 255, 255, 0.7);
    padding: 5px;
    margin: 0px auto;
    width: 400px;
    border-radius: 80px;
    box-shadow: 0px 0px 10px gray;
}

.add {
    font-family: 'Indie Flower', cursive;
    padding: 10px 20px;
    margin: 10px;
    border: none;
    background-color: #e305a8;
    color: white;
    border-radius: 5px;
    cursor: pointer;
}
.view {
    font-family: 'Indie Flower', cursive;
    padding: 10px 20px;
    margin: 10px;
    border: none;
    background-color: #0077ff;
    color: white;
    border-radius: 5px;
    cursor: pointer;
}
.edit {
    font-family: 'Indie Flower', cursive;
    padding: 10px 20px;
    margin: 10px;
    border: none;
    background-color: #e305a8;
    color: white;
    border-radius: 5px;
    cursor: pointer;
}
.mark {
    font-family: 'Indie Flower', cursive;
    padding: 10px 20px;
    margin: 10px;
    border: none;
    width: 20;
    height: 10;
    background-color: #0077ff;
    color: white;
    border-radius: 5px;
    cursor: pointer;
}
.exit {
    font-family: 'Indie Flower', cursive;
    padding: 10px 20px;
    margin: 10px;
    border: none;
    background-color: #ff0000;
    color: white;
    border-radius: 5px;
    cursor: pointer;
}
.start1{
    font-family: 'Indie Flower', cursive;
    padding: 10px 20px;
    margin: 10px;
    border: none;
    background-color: #00ff0d;
    color: rgb(0, 0, 0);
    border-radius: 5px;
    cursor: pointer;
}

input, select {
    font-family: 'Indie Flower', cursive;
    padding: 10px;
    margin: 10px;
    width: 80%;
}

table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    font-family: 'Indie Flower', cursive;
    padding: 10px;
    border-bottom: 1px solid gray;
}

a {
    text-decoration: none;
}
.btn2 {
    background-color: red;
}
h2 {
    font-family: 'Indie Flower', cursive;
}
h1 {
    font-size: 100px;
}
h3 {
    font-size: 40px;
}
.mard {
    bottom:10px;
}
.menu {
display: flex;           
flex-direction: column;  
gap: -10px;               
align-items: center;     
}
