#JAVA

    import java.util.ArrayList;
    import java.util.Scanner;

    class Subject {
        String name;
        int hours;
        String progress;

        Subject(String name, int hours, String progress) {
            this.name = name;
            this.hours = hours;
            this.progress = progress;
        }
    }


    public class PLANIFY {

        static ArrayList<Subject> subjects = new ArrayList<>();
        static Scanner scanner = new Scanner(System.in);

        public static void main(String[] args) {
            System.out.println("                                    Welcome to PLANIFY                                     ");
            System.out.println("                        Let's start your plan with a TO-DO List!                          ");
            System.out.println("                                                                                       ");
            while (true) {
                System.out.println("\n═══════════════════════════     TO-DO LIST SYSTEM      ════════════════════════════════");
                System.out.println("```````````````````````````````````````````````````````````````````````````````````````");
                System.out.println("[1] Add Task");
                System.out.println("[2] View Assignment(s)");
                System.out.println("[3] Edit/Remove Task(s)");
                System.out.println("[4] Mark Task Progress");
                System.out.println("[5] Exit");

                System.out.print("\nEnter an option: ");
                int option = -1;
                try {
                    option = Integer.parseInt(scanner.nextLine());
                } catch (NumberFormatException e) {
                    System.out.println("\nOut of range. Try again.");
                    continue;
                }

                switch (option) {
                    case 1 -> addSubject();
                    case 2 -> viewSchedule();
                    case 3 -> editRemoveSubject();
                    case 4 -> markProgress();
                    case 5 -> {
                        System.out.println("Do you want to exit? (Yes or No): ");
                        String action = scanner.nextLine().trim();
                            if (action.equalsIgnoreCase("No")) {
                                    System.out.println("\n                               Welcome back to PLANIFY                                  ");
                                    System.out.println("                        Let's start your plan with a TO-DO List!                          ");
                            }
                            else if (action.equalsIgnoreCase("Yes")){
                                System.out.println("\nThank you for using PLANIFY! I hope to have you next time. :)");
                                return;
                            }
                            else {
                                System.out.println("Invalid input.");
                            }

                    }
                    default -> System.out.println("\nInvalid Option. Try again.");
                }
            }
        }

        static void addSubject() {
            System.out.println("\n  +++ Add your PLANify +++  ");
            System.out.print("> Enter a task: ");
            String name = scanner.nextLine().trim();

            if (name.isEmpty()) {
                System.out.println("\nTask name cannot be empty.");
                return;
            }

            for (Subject s : subjects) {
                if (s.name.equalsIgnoreCase(name)) {
                    System.out.println("\n> Task already added.");
                    return;
                }
            }

            System.out.print("> Enter number of minutes: ");
            int hours;
            try {
                hours = Integer.parseInt(scanner.nextLine());
            } catch (NumberFormatException e) {
                System.out.println("\nInvalid input. Try again.\n");
                return;
            }

            System.out.print("> Current progress? (Type 'N' for NOT STARTED and 'O' for ON-GOING): ");
            String progress = scanner.nextLine().trim();

            if (progress.equalsIgnoreCase("N")) {
                progress = "NOT STARTED";
                subjects.add(new Subject(name, hours, progress));
                System.out.println("\nSuccessfully added " + name + "!");}
                else if (progress.equalsIgnoreCase("O")) {
                    progress = "ON-GOING";
                    subjects.add(new Subject(name, hours, progress));
                    System.out.println("\nSuccessfully added " + name + "!");
                }
            else {
                System.out.println("\nInvalid input. Try again.\n");
            }
        }

        static void viewSchedule() {
            System.out.println("\n ** Assignment(s) **");

            if (subjects.isEmpty()) {
                System.out.println("╭─────────────────────────────────────╮");
                System.out.println("|       No task at the moment...     |");
                System.out.println("╰─────────────────────────────────────╯");
                return;
            }

            if (!subjects.isEmpty()) {
                System.out.println("\n* TASKS *");
                System.out.println("╭───────────────────────────────╮");
                System.out.printf("%-15s %-10s %-10s%n", "Tasks", "Minutes", "Progress");
                System.out.println("-----------------------------------");
                for (Subject s : subjects) {
                    System.out.printf("%-15s %-10d %-10s%n", s.name, s.hours, s.progress);
                }
                System.out.println("╰───────────────────────────────╯");
            }
        }

        static void editRemoveSubject() {
            System.out.println("\nEdit/Remove Task(s)");
            if (subjects.isEmpty()) {
                System.out.println("\n╭─────────────────────────────────────╮");
                System.out.println("|      No task to edit or remove.     |");
                System.out.println("╰─────────────────────────────────────╯");
                return;
            }

            for (int i = 0; i < subjects.size(); i++) {
                Subject s = subjects.get(i);
                System.out.printf("[%d] %s | Minutes: %d | Progress: %s%n", i + 1, s.name, s.hours, s.progress);
            }

            System.out.print("\nEnter a choice: ");
            int choice;
            try {
                choice = Integer.parseInt(scanner.nextLine());
            } catch (NumberFormatException e) {
                System.out.println("Invalid task number.");
                return;
            }

            if (choice < 1 || choice > subjects.size()) {
                System.out.println("\nInvalid task number.");
                return;
            }

            Subject selected = subjects.get(choice - 1);
            System.out.print("Type 'E' to edit or 'R' to remove: ");
            String action = scanner.nextLine().trim();

            if (action.equalsIgnoreCase("E")) {
                System.out.print("Enter a new task name: ");
                String newName = scanner.nextLine();
                System.out.print("Enter a new minute: ");
                int newHours;
                try {
                    newHours = Integer.parseInt(scanner.nextLine());
                } catch (NumberFormatException e) {
                    System.out.println("Invalid input.");
                    return;
                }
                selected.name = newName;
                selected.hours = newHours;
                System.out.println("\nSuccessfully edited to " + newName + "!");
            } else if (action.equalsIgnoreCase("R")) {
                subjects.remove(choice - 1);
                System.out.println("\nSuccessfully removed " + selected.name + "!");
            } else {
                System.out.println("\nInvalid option.");
            }
        }

        static void markProgress() {
            System.out.println("\nMark task progress");
            if (subjects.isEmpty()) {
                System.out.println("\nNo task to mark.");
                return;
            }

            for (int i = 0; i < subjects.size(); i++) {
                Subject s = subjects.get(i);
                System.out.printf("[%d] %s | Hours: %s | Current Progress: %s%n", i + 1, s.name,s.hours, s.progress);
            }

            System.out.print("\nEnter a task number to mark: ");
            int choice;
            try {
                choice = Integer.parseInt(scanner.nextLine());
            } catch (NumberFormatException e) {
                System.out.println("Invalid task number.");
                return;
            }

            if (choice < 1 || choice > subjects.size()) {
                System.out.println("\nInvalid task number.");
                return;
            }

            Subject selected = subjects.get(choice - 1);
            System.out.print("Mark as done? (Type 'D' for DONE,'O' for ON-GOING,'N' for NO.): ");
            String mark = scanner.nextLine().trim();

            if (mark.equalsIgnoreCase("D")) {
                subjects.remove(choice - 1);
                selected.progress = "DONE";
                System.out.println("\nSuccessfully marked " + selected.name + " as DONE!");
            }
            else if (mark.equalsIgnoreCase("N")) {
                System.out.println("\nNo changes are made.");
            }
            else if (mark.equalsIgnoreCase("O")) {
                selected.progress = "ON-GOING";
                subjects.add(selected);
                System.out.println("\nSuccessfully marked " + selected.name + " as ON-GOING!");
            }else {
                System.out.println("\nInvalid input.");
            }
        }
    }



#HTML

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
