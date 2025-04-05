# Задание №5(1): Классы и объекты: управление солдатом

Описать класс `Soldier` (солдат) со следующими полями и методами.

1. Приватное целочисленное поле `x` — должно иметь начальное значение `0`.
2. Приватное целочисленное поле `y` — должно иметь начальное значение `0`.
3. Приватное целочисленное поле `direction` — должно иметь начальное значение `0`.
4. Публичный метод `right()` — не должен иметь параметров и возвращаемого значения.
5. Публичный метод `left()` — не должен иметь параметров и возвращаемого значения.
6. Публичный метод `stepForward()` — не должен иметь параметров и возвращаемого значения.
7. Публичный метод `output()` — не должен иметь параметров и возвращаемого значения.

Поля `x` и `y` хранят координаты солдата. Поле `direction` хранит направление, в котором смотрит солдат:

* если `direction == 0`, то солдат повёрнут на север;
* если `direction == 1`, то солдат повёрнут на восток;
* если `direction == 2`, то солдат повёрнут на юг;
* если `direction == 3`, то солдат повёрнут на запад.

Метод `right()` должен поворачивать солдата направо, изменяя его поле `direction`:

* если `direction == 0`, то присвоить этому полю значение `1`;
* если `direction == 1`, то присвоить этому полю значение `2`;
* если `direction == 2`, то присвоить этому полю значение `3`;
* если `direction == 3`, то присвоить этому полю значение `0`.

Метод `left()` должен поворачивать солдата налево, изменяя его поле `direction`:

* если `direction == 0`, то присвоить этому полю значение `3`;
* если `direction == 1`, то присвоить этому полю значение `0`;
* если `direction == 2`, то присвоить этому полю значение `1`;
* если `direction == 3`, то присвоить этому полю значение `2`.

Метод `stepForward()` должен перемещать солдата в направлении, в котором он смотрит, изменяя его поле `x` или поле `y`:

* если `direction == 0`, то увеличить на `1` значение поля `y`;
* если `direction == 1`, то увеличить на `1` значение поля `x`;
* если `direction == 2`, то уменьшить на `1` значение поля `y`;
* если `direction == 3`, то уменьшить на `1` значение поля `x`.

Метод `output()` должен выводить состояние объекта (значение всех его полей) в следующей форме:

```
x = 0, y = 0, direction = 0
```

Далее написать класс `Main` с методом `main`, в котором будет создаваться объект класса `Soldier`:

```java
public class Main {
    public static void main(String[] args) {
        Soldier soldier = new Soldier();
        soldier.output();
        soldier.stepForward();
        soldier.output();
        soldier.right();
        soldier.output();
        soldier.stepForward();
        soldier.output();
        soldier.right();
        soldier.output();
        soldier.stepForward();
        soldier.output();
        soldier.right();
        soldier.output();
        soldier.stepForward();
        soldier.output();
        soldier.stepForward();
        soldier.output();
        soldier.left();
        soldier.output();
        soldier.stepForward();
        soldier.output();
        soldier.left();
        soldier.output();
        soldier.stepForward();
        soldier.output();
        soldier.left();
        soldier.output();
        soldier.stepForward();
        soldier.output();
    }
}
```

Вывод после запуска этой программы должен быть следующим:

```
x = 0, y = 0, direction = 0
x = 0, y = 1, direction = 0
x = 0, y = 1, direction = 1
x = 1, y = 1, direction = 1
x = 1, y = 1, direction = 2
x = 1, y = 0, direction = 2
x = 1, y = 0, direction = 3
x = 0, y = 0, direction = 3
x = -1, y = 0, direction = 3
x = -1, y = 0, direction = 2
x = -1, y = -1, direction = 2
x = -1, y = -1, direction = 1
x = 0, y = -1, direction = 1
x = 0, y = -1, direction = 0
x = 0, y = 0, direction = 0
```

[Пример использования классов и объектов](../tree/main/example-11-classes-and-objects/src)

[Пример использования инкапсуляции](../tree/main/example-12-encapsulation/src)