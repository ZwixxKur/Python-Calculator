# Python-Calculator

from tkinter import *

# функция для обработки нажатий кнопок
def click(button_text):
    current = entry.get()
    if button_text == "=":
        try:
            result = str(eval(current))
            entry.delete(0, END)
            entry.insert(END, result)
        except:
            entry.delete(0, END)
            entry.insert(END, "Ошибка")
    elif button_text == "C":
        entry.delete(0, END)
    else:
        entry.insert(END, button_text)

# создаем окно
root = Tk()
root.title("Калькулятор")

# поле для ввода
entry = Entry(root, width=20, font=("Arial", 18), borderwidth=5, relief="ridge", justify="right")
entry.grid(row=0, column=0, columnspan=4, padx=5, pady=5)

# кнопки калькулятора
buttons = [
    ("7", 1, 0), ("8", 1, 1), ("9", 1, 2), ("/", 1, 3),
    ("4", 2, 0), ("5", 2, 1), ("6", 2, 2), ("*", 2, 3),
    ("1", 3, 0), ("2", 3, 1), ("3", 3, 2), ("-", 3, 3),
    ("0", 4, 0), (".", 4, 1), ("=", 4, 2), ("+", 4, 3),
    ("C", 5, 0)
]

# добавляем кнопки в окно
for (text, row, col) in buttons:
    Button(root, text=text, width=5, height=2, font=("Arial", 14),
           command=lambda t=text: click(t)).grid(row=row, column=col, padx=2, pady=2)

root.mainloop()
