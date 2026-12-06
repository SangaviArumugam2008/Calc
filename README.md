# Ex.06 Design of a Standard Calculator
## Date:06.12.2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
index.html
<html>
<head>
    <title>Simple Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h3>A.Sangavi 26017697</h3>
    </header>

    <div class="calculator">
        <h2>Calculator</h2>

        <input type="text" id="display" readonly>

        <div class="buttons">
            <button onclick="clearDisplay()">C</button>
            <button onclick="addValue('/')">/</button>
            <button onclick="addValue('*')">*</button>
            <button onclick="addValue('-')">-</button>

            <button onclick="addValue('7')">7</button>
            <button onclick="addValue('8')">8</button>
            <button onclick="addValue('9')">9</button>
            <button onclick="addValue('+')">+</button>

            <button onclick="addValue('4')">4</button>
            <button onclick="addValue('5')">5</button>
            <button onclick="addValue('6')">6</button>
            <button onclick="calculate()">=</button>

            <button onclick="addValue('1')">1</button>
            <button onclick="addValue('2')">2</button>
            <button onclick="addValue('3')">3</button>
            <button onclick="addValue('0')">0</button>
        </div>
    </div>

    <script>
        function addValue(value) {
            document.getElementById("display").value += value;
        }

        function clearDisplay() {
            document.getElementById("display").value = "";
        }

        function calculate() {
            try {
                let result = eval(document.getElementById("display").value);
                document.getElementById("display").value = result;
            }
            catch {
                document.getElementById("display").value = "Error";
            }
        }
    </script>
    <footer>
        <p>A.Sangavi 26017697</p>
    </footer>

</body>
</html>
style.css

body {
    background-color: lightblue;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    align-items: center;
    min-height: 100vh;
    font-family: Arial;
}
header
{
    background-color: navy;
    color: white;
    width: 100%;
    text-align: center;
    padding: 10px;
}

.calculator {
    background-color: white;
    padding: 20px;
    border-radius: 15px;
    width: 250px;
    text-align: center;
}

h2 {
    color: black;
}

#display {
    width: 90%;
    height: 40px;
    margin-bottom: 15px;
    font-size: 20px;
    text-align: right;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

button {
    height: 45px;
    font-size: 18px;
    border: none;
    border-radius: 5px;
    background-color: lightgray;
    cursor: pointer;
}

button:hover {
    background-color: skyblue;
}
footer{
    background-color: navy;
    color: white;
    width: 100%;
    text-align: center;
    padding: 10px;
}

```
## OUTPUT:
![alt text](<Screenshot (55).png>)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
