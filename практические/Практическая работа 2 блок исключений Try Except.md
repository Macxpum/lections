В ниже представленном коде необходимо реализовать следующие функции:
1. Проверку вводимых чисел (с использованием бесконечного цикла **while**)
2. Проверку математических операций
3. Правильность возвращаемого значения функцией **show_menu()**
4. Реализовать преобразование введеных чисел в целые (путем ввода новых чисел, или округлением уже введеных "вверх"/"вниз" на выбор пользвателя) для коректной рботы целочисленного деления и остатка от деления

```python
print("===== Калькулятор 3000 =====")
def switch_off():
	if (input("Повторить? (y/n) ")).lower() != "y":
		exit()

def show_menu():
	print("\nВозможные операции:")
	print("Сложение - 1")
	print("Вычитание - 2")
	print("Умножение - 3")
	print("Деление - 4")
	print("Целочисленное деление - 5")
	print("Остаток от деления - 6")
	print("Выход - 7")
	return input("\nВведите номер операции: ")
	
while True:
	print("Введите числа:")
	number1 = input("Число 1: ")
	number2 = input("Число 2: ")
	
	match show_menu():
		case 1:
			print(f"{nimber1} + {number2} = {nimber1 + number2}")
		case 2:
			print(f"{nimber1} - {number2} = {nimber1 - number2}")
		case 3:
			print(f"{nimber1} * {number2} = {nimber1 * number2}")
		case 4:
			print(f"{nimber1} / {number2} = {nimber1 / number2}")
		case 5:
			print(f"{nimber1} // {number2} = {nimber1 // number2}")
		case 6:
			print(f"{nimber1} % {number2} = {nimber1 % number2}")
		case 7:
			exit()
	switch_off()
```