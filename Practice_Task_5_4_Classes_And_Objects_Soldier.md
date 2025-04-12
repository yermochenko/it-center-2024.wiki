# Задание №5(4): Классы и объекты: управление солдатом

Создайте новый пустой проект, в который:

* добавьте (скопируйте) созданный в рамках [Задания №5(1): Классы и объекты: управление солдатом](Practice_Task_5_1_Classes_And_Objects_Soldier) класс `Soldier`.

* скопируйте в корень проекта библиотеку [commander.jar](Practice_Task_5_4_Classes_And_Objects_Soldier_files/commander.jar) и подключите её в настройках проекта, как это было описано в [Задании №3(1)*: Простейшая банковская система](Practice_Task_3_1_Bank_System).

* добавьте в проект класс `Main` со следующим кодом:

```java
import by.vsu.Commander;

public class Main {
	public static void main(String[] args) {
		Soldier soldier = new Soldier();
		Commander.leadSoldier(soldier);
	}
}
```

* запустите созданный класс. Если всё было описано верно, должно открыться окно, в котом будет изображено минное поле, по которому алгоритм, реализованный в библиотеке, будет вести солдата по минному полю.