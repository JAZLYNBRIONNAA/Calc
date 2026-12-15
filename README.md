# Ex.06 Design of a Standard Calculator
## Date:13.12.2026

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
html
```
<html>
<head>
    <title>Calculator</title>
    <link href="calc.css"  rel="stylesheet">
    <script src="calc.js" defer></script>
</head>
<body>
    <h1>CALCULATOR</h1>
    <h2>JAZLYNBRIONNA A- 26016009</h2>
    <div class="calculator">
        <input type="text" id="display" disabled>
        <div class="buttons">
            <button onclick="clearDisplay()">AC</button>
            <button onclick="deleteLast()">DEL</button>
            <button onclick="appendValue('/')">/</button><br>
            <button onclick="appendValue('7')">7</button>
            <button onclick="appendValue('8')">8</button>
            <button onclick="appendValue('9')">9</button>
            <button onclick="appendValue('*')">*</button>
            <button onclick="appendValue('4')">4</button>
            <button onclick="appendValue('5')">5</button>
            <button onclick="appendValue('6')">6</button>
            <button onclick="appendValue('-')">-</button>
            <button onclick="appendValue('1')">1</button>
            <button onclick="appendValue('2')">2</button>
            <button onclick="appendValue('3')">3</button>
            <button onclick="appendValue('+')">+</button>
            <button onclick="appendValue('%')">%</button>
            <button onclick="appendValue('0')">0</button>
            <button onclick="appendValue('.')">.</button>
            <button class="equal" onclick="calculate()">=</button>
        </div>
    </div>
</body>
</html>
```
css
```
body {
    background-color: lightblue;
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
}
.calculator {
    background-color: indigo;
    width: 335px;
    padding: 20px;
    margin-top: 50px;
}
#display {
    width: 95%;
    height: 80px;
    margin-bottom: 15px;
    font-size: 35px;
    color:black
}
.buttons {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 22px;
}
button {
    width: 65px;
    height: 50px;
    background-color: linen;
    border: none;
    font-size: 18px;
}
button:hover {
    background-color: gainsboro;
}
.equal {
    background-color: rgb(210, 210, 245);
}
.equal:hover {
    background-color: gainsboro;
}
```
JavaScript
```
function appendValue(value) 
{
    document.getElementById('display').value += value;
}
function clearDisplay() 
{
    document.getElementById('display').value = '';
}
function deleteLast() 
{
    let display = document.getElementById('display');
    display.value = display.value.slice(0, -1);
}
function calculate() 
{
    let display = document.getElementById('display');
    try 
    {
        display.value = eval(display.value);
    }
    catch 
    {
        display.value = 'Error';
    }
}
```

## OUTPUT:
![alt text](<Screenshot (62).png>)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
