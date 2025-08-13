# Calculator App (Python - Tkinter)

A basic calculator application built using Python and Tkinter. This app performs standard arithmetic operations such as addition, subtraction, multiplication, and division through a simple graphical user interface.

### Features

- Addition, Subtraction, Multiplication, Division
- Graphical User Interface (GUI) using Tkinter
- Input display and clear functionality
- Error handling for invalid operations (e.g., division by zero)

### Screenshot

*(Optional: Add a screenshot of the app window here)*

### Technologies Used

- Python 3
- Tkinter (built-in Python GUI library)

###  Getting Started

Follow the steps below to run the calculator on your local machine.

#### Prerequisites

- Python 3 installed on your system  
  [Download Python](https://www.python.org/downloads/)

#### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/calculator-app.git

2. Navigate to the project directory:
cd calculator-app

3. Run the calculator:
python calculator.py

# Project Structure

calculator-app/
└── calculator.py

# Example Code
Here’s the basic structure of the calculator:

import tkinter as tk

def on_click(value):
    entry.insert(tk.END, value)

def clear():
    entry.delete(0, tk.END)

def calculate():
    try:
        result = eval(entry.get())
        entry.delete(0, tk.END)
        entry.insert(tk.END, str(result))
    except:
        entry.delete(0, tk.END)
        entry.insert(tk.END, "Error")

root = tk.Tk()
root.title("Calculator")

entry = tk.Entry(root, width=16, font=("Arial", 24), borderwidth=2, relief="solid")
entry.grid(row=0, column=0, columnspan=4)

buttons = [
    ('7',1,0), ('8',1,1), ('9',1,2), ('/',1,3),
    ('4',2,0), ('5',2,1), ('6',2,2), ('*',2,3),
    ('1',3,0), ('2',3,1), ('3',3,2), ('-',3,3),
    ('0',4,0), ('.',4,1), ('=',4,2), ('+',4,3),
    ('C',5,0)
]

for (text, row, col) in buttons:
    if text == '=':
        tk.Button(root, text=text, width=5, height=2, command=calculate).grid(row=row, column=col)
    elif text == 'C':
        tk.Button(root, text=text, width=22, height=2, command=clear).grid(row=row, column=col, columnspan=4)
    else:
        tk.Button(root, text=text, width=5, height=2, command=lambda val=text: on_click(val)).grid(row=row, column=col)

root.mainloop()

# Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

# License
This project is licensed under the MIT License.

