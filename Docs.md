## Overview

Basic functionality entails:
- Addition
- Subtraction
- Division
- Multiplication

of integers and doubles.

## Adding functionality

Additional functionality can be implemented by:
1. In the `onButtonPressed` method, add `buttonText == "*operand*"` as a condition to
```
else if (buttonText == "+" ||
        buttonText == "-" ||
        buttonText == "/" ||
        buttonText == "X")
```

2. In the `onButtonPressed` method, add
```
if (operand == "*operand*") {
        tempOutput = *calculation*.toString();
      }
```
   to the list of 'if's at
```
else if (buttonText == "=") {
      num2 = double.parse(output);

      if (operand == "+") {
        tempOutput = (num1 + num2).toString();
      }
      if (operand == "-") {
        tempOutput = (num1 - num2).toString();
      }
      if (operand == "X") {
        tempOutput = (num1 * num2).toString();
      }
      if (operand == "/") {
        tempOutput = (num1 / num2).toString();
      }

```
3. Add a new Row and Button with
```
new Row(children: [
                buildButton("*operand*"),
                buildButton(""),
                buildButton(""),
                buildButton(""),
              ]),
```

in 
```
new Column(children: [
              new Row(children: [
                buildButton("7"),
                buildButton("8"),
                buildButton("9"),
                buildButton("/"),
              ]),
              new Row(children: [
                buildButton("4"),
                buildButton("5"),
                buildButton("6"),
                buildButton("X"),
              ]),
              new Row(children: [
                buildButton("1"),
                buildButton("2"),
                buildButton("3"),
                buildButton("-"),
              ]),
              new Row(children: [
                buildButton("."),
                buildButton("0"),
                buildButton("00"),
                buildButton("+"),
              ]),
              new Row(children: [
                buildButton("CLEAR"),
                buildButton("="),
              ]),
            ])
```