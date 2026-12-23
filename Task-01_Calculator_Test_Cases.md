# Task-01: Write Test Cases for a Simple Calculator Application

| Test Case ID | Category | Test Description | Preconditions | Test Steps | Expected Results |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC_01** | Basic Operations | Verify addition of two positive integers | Calculator app is open and display is cleared (0). | 1. Enter 5<br>2. Click +<br>3. Enter 3<br>4. Click = | Display shows 8. |
| **TC_02** | Basic Operations | Verify subtraction of two positive integers | Calculator app is open and display is cleared (0). | 1. Enter 10<br>2. Click -<br>3. Enter 4<br>4. Click = | Display shows 6. |
| **TC_03** | Basic Operations | Verify multiplication of two positive integers | Calculator app is open and display is cleared (0). | 1. Enter 7<br>2. Click *<br>3. Enter 6<br>4. Click = | Display shows 42. |
| **TC_04** | Basic Operations | Verify division of two positive integers | Calculator app is open and display is cleared (0). | 1. Enter 20<br>2. Click /<br>3. Enter 4<br>4. Click = | Display shows 5. |
| **TC_05** | Negative Numbers | Verify addition with negative numbers | Calculator app is open and display is cleared (0). | 1. Enter -5<br>2. Click +<br>3. Enter -3<br>4. Click = | Display shows -8. |
| **TC_06** | Negative Numbers | Verify subtraction resulting in a negative number | Calculator app is open and display is cleared (0). | 1. Enter 4<br>2. Click -<br>3. Enter 9<br>4. Click = | Display shows -5. |
| **TC_07** | Negative Numbers | Verify multiplication of two negative numbers | Calculator app is open and display is cleared (0). | 1. Enter -4<br>2. Click *<br>3. Enter -5<br>4. Click = | Display shows 20. |
| **TC_08** | Decimal Numbers | Verify addition with decimal numbers | Calculator app is open and display is cleared (0). | 1. Enter 2.5<br>2. Click +<br>3. Enter 1.25<br>4. Click = | Display shows 3.75. |
| **TC_09** | Decimal Numbers | Verify division resulting in a decimal value | Calculator app is open and display is cleared (0). | 1. Enter 5<br>2. Click /<br>3. Enter 2<br>4. Click = | Display shows 2.5. |
| **TC_10** | BODMAS / Order | Verify BODMAS rule (multiplication before addition) | Calculator app is open and display is cleared (0). | 1. Enter 2 + 3 * 4<br>2. Click = | Display shows 14 (not 20). |
| **TC_11** | BODMAS / Order | Verify BODMAS rule with brackets | Calculator app is open and brackets are supported. | 1. Enter (2 + 3) * 4<br>2. Click = | Display shows 20. |
| **TC_12** | Invalid Inputs | Verify division by zero handling | Calculator app is open and display is cleared (0). | 1. Enter 9<br>2. Click /<br>3. Enter 0<br>4. Click = | App handles error gracefully and displays 'Cannot divide by zero' or 'Error' without crashing. |
| **TC_13** | Invalid Inputs | Verify non-numeric character input | Calculator app is open and keyboard input is active. | 1. Type alphabetic or special characters (e.g., abc@#)<br>2. Observe display | Non-numeric characters are ignored or rejected; an invalid input warning is shown if applicable. |
| **TC_14** | Invalid Inputs | Verify multiple decimal points in a single number | Calculator app is open and display is cleared (0). | 1. Enter 3<br>2. Click .<br>3. Enter 1<br>4. Click .<br>5. Enter 4 | Second decimal point is ignored; display reads 3.14. |
| **TC_15** | Invalid Inputs | Verify consecutive arithmetic operators | Calculator app is open and display is cleared (0). | 1. Enter 8<br>2. Click +<br>3. Click *<br>4. Enter 2<br>5. Click = | Either the operator updates to * (evaluating 8 * 2 = 16) or an invalid syntax message is shown. |
| **TC_16** | Controls & Reset | Verify Clear (C / AC) button functionality | A calculation or number is currently shown on display. | 1. Enter 123 + 45<br>2. Click C / AC | Display resets to 0 and clears stored expression/memory. |
