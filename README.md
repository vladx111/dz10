# Практическая работа. Трапеция

## Условие задачи

Написать программу для работы с трапецией. Пользователь вводит верхнее основание, нижнее основание и высоту, затем выбирает действие:

1. Рассчитать площадь.
2. Вывести определение трапеции.
3. Нарисовать трапецию выбранным символом.

## 1. Алгоритм и блок-схема

### Алгоритм

1. Начало.
2. Ввести основания и высоту трапеции.
3. Показать меню действий.
4. Если выбран пункт 1, вычислить площадь по формуле S = (a + b) * h / 2.
5. Если выбран пункт 2, вывести определение трапеции.
6. Если выбран пункт 3, запросить символ и нарисовать трапецию.
7. Завершение.

### Блок-схема

![Блок-схема программы](trapezoid_flow.png)

Исходник блок-схемы для draw.io: [trapezoid_flow.drawio](trapezoid_flow.drawio).

## 2. Реализация программы

Исходный файл программы находится в `trapezoid.c`.

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <locale.h>

float area_trapezoid(float, float, float);
void print_definition(void);
void draw_trapezoid(int, int, int, char);

int main(void) {
    setlocale(LC_ALL, "Russian");

    int a, b, h;
    int choice;
    char symbol;

    printf("Введите верхнее основание, нижнее основание и высоту: ");
    scanf("%d %d %d", &a, &b, &h);

    if (a <= 0 || b <= 0 || h <= 0) {
        printf("Размеры должны быть больше нуля.\n");
        return 1;
    }

    printf("\n1. Рассчитать площадь\n");
    printf("2. Вывести определение\n");
    printf("3. Нарисовать трапецию\n");
    printf("Выберите пункт меню: ");
    scanf("%d", &choice);

    if (choice == 1) {
        printf("Площадь трапеции = %.2f\n", area_trapezoid(a, b, h));
    }
    else if (choice == 2) {
        print_definition();
    }
    else if (choice == 3) {
        printf("Введите символ для рисунка: ");
        scanf(" %c", &symbol);
        draw_trapezoid(a, b, h, symbol);
    }
    else {
        printf("Такого пункта меню нет.\n");
    }

    return 0;
}

float area_trapezoid(float a, float b, float h) {
    return (a + b) * h / 2;
}

void print_definition(void) {
    printf("Трапеция — это четырёхугольник, у которого две стороны параллельны.\n");
}

void draw_trapezoid(int a, int b, int h, char symbol) {
    int max_width = a;

    if (b > max_width) {
        max_width = b;
    }

    for (int i = 0; i < h; i++) {
        int width = a;

        if (h > 1) {
            width = a + (b - a) * i / (h - 1);
        }

        for (int j = 0; j < (max_width - width) / 2; j++) {
            printf(" ");
        }

        for (int j = 0; j < width; j++) {
            printf("%c", symbol);
        }

        printf("\n");
    }
}
```

## 3. Результаты работы программы

При основаниях 4 и 8 и высоте 5 площадь равна 30.

При выборе рисования и символа `*` программа выводит:

```text
  ****
 *****
 ******
*******
********
```

## 4. Информация о разработчике

ФИО: Куцерубов Владислав Сергеевич  
Группа: бТИИ-261
