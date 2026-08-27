# registrator-smal-programm
регистатор небольшая программа
class Widget():
    def __init__(self, text, x, y):
        self.text = text
        self.x = x
        self.y = y
    def print_info(self):
        print('Надпись:', self.text)
        print('Расположение:', self.x, self.y)

class Button(Widget):
    def __init__(self, text, x, y, is_clicked):
        super().__init__(text, x, y)
        self.is_clicked = is_clicked
    def click(self):
        self.is_clicked = True
        print('Вы зарегистрированы')
    #дополненные свойства класса (в конструкторе)
button1 = Button('Учавствовать', 100, 100, False)
button1.print_info()
a = input('Хотите зарегистрироваться? (да/нет):')
if a == 'да':
    button1.click()
else:
    print('А жаль!')

#создай экземпляр класса Button
#если на вопрос «Хотите зарегистрироваться?» пользователь ответил «да», то примените метод click
