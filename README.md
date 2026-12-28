# "Основы Программирования"    1 курс

Репозиторий для выполнения лабораторных работ в рамках курса "Основы Программирования" кафедры ИУ5. [https://github.com/iu5git/cpp/blob/main/README.md](https://github.com/iu5git/cpp/blob/main/README.md)

Сайт по курсу [https://iu5git.github.io/cpp/](https://iu5git.github.io/cpp/)

&nbsp;

- ### Лекции
  - [Лекция 1](https://iu5git.github.io/cpp/meta/lecture-01.html) &emsp;<u>Введение в программирование и современный C++</u>
    - *Основные понятия*
    - *Современный C++*
    - *Парадигмы программирования*
    - *Инструменты разработчика*
    - *Правила современного программирования*
  - [доп к лекции `proGit`](https://iu5git.github.io/cpp/meta/proGit.html) &emsp;<u>git и GitHub</u>

  - [Лекция 2](https://iu5git.github.io/cpp/meta/lecture-02.html) &emsp;<u>Типы данных, переменные и операторы</u>
      - *Фундаментальные типы, константы, литералы, переменные*
      - *Операторы*
      - *Преобразование типов*
      - *Условия*
      - *дополнительная глава `Namespace`*
  - [Лекция 3](https://iu5git.github.io/cpp/meta/lecture-03.html) &emsp;<u>Циклы</u>
    - *`while`, `do-while`, `for`*
    - *Циклы и управление их выполнением: `break`, `continue`*
    - *Область видимости переменных*
    - *Вложенные циклы*
  - [Лекция 4](https://iu5git.github.io/cpp/meta/lecture-04.html) &emsp;<u>Функции</u>
    - *параметры, аргументы, возвращаемое значение.*
    - *Локальные и статические переменные функций*
    - *Передача по значению*
    - *Перегрузка функций*
    - *Рекурсия*
  - [Лекция 5](https://iu5git.github.io/cpp/meta/lecture-05.html) &emsp;<u>Организация многофайлового проекта в C++</u>
    - *Препроцессор и его директивы*
    - *Заголовочные файлы*
    - *`scope`, `lifetime` и `linkage`*
  - [Лекция 6](https://iu5git.github.io/cpp/meta/lecture-06.html) &emsp;<u>Составные типы данных - Указатели и Ссылки</u>
    - *Составные типы данных*
    - *Указатель на объект*
    - *`lvalue` и `rvalue` - Категории значений*
    - *Ссылки `lvalue references`*
  - [Лекция 7](https://iu5git.github.io/cpp/meta/lecture-07.html) &emsp;<u>Массивы и указатели</u>
    - *Массивы, объявление, инициализация, адресация к элементам, цикл `range-based for`*
    - *Многомерные массивы в стиле C*
    - *Устройство памяти процессора, работа стека*
  - [Лекция 8](https://iu5git.github.io/cpp/meta/lecture-08.html) &emsp;<u>Строки в C++: char-массивы и C-строка</u>
    - *Строки в стиле C*
    - *Кодировки символов: ASCII и UTF-8*
    - *Арифметика указателей и индексация*
  - [Лекция 9](https://iu5git.github.io/cpp/meta/lecture-09.html) &emsp;<u>Динамическая память: new, delete, new[], delete[]</u>
    - *Динамическое распределение отдельных переменных*
    - *Динамическое выделение памяти в массивах*
    - *Указатели на указатели и динамические многомерные массивы*
    - *Висячие указатели*
    - *Указатели на `void`*
  - [Лекция 10](https://iu5git.github.io/cpp/meta/lecture-10.html) &emsp;<u>Умные указатели и RAII</u>
    - *RAII*
    - *`unique_ptr`, `shared_ptr`, `weak_ptr`*
  - [Лекция 11](https://iu5git.github.io/cpp/meta/lecture-11.html) &emsp;<u>Пользовательские типы данных</u>
    - *Перечисления без области видимости (`enum`)*
    - *Перечисления с ограниченной областью видимости (`enum class`)*
    - *Структуры (`struct`)*
  - [Лекция 12](https://iu5git.github.io/cpp/meta/lecture-12.html) &emsp;<td valign="top" markdown="1"><u>Ввод и вывод в C++: <code>iostream</code>, <code>cin</code>, <code>cout</code>, <code>cerr</code></u></td>
    - *Входные и выходные (I/O) потоки*
    - *Манипуляторы*
    - *Потоковые классы для работы со строками (`<sstream>`)*
    - *Состояния потока и проверка входных данных*
  - [Лекция 13](https://iu5git.github.io/cpp/meta/lecture-13.html) &emsp;<u>Работа с файлами в C++</u>
    - *Базовый ввод-вывод файлов*
    - *Чтение и запись текстовых файлов*
    - *Произвольный файловый ввод-вывод*
    - *Чтение и запись файла одновременно с использованием `fstream`*
  - [Лекция 14](https://iu5git.github.io/cpp/meta/lecture-14.html) &emsp;<u>Обработка ошибок и исключения в C++</u>
    - *Обработка ошибок, `cerr` и `exit()`*
    - *`assert` и `static_assert`, `NDEBUG`*
    - *Базовая обработка исключений*
    - *Обработка исключений и раскручивание стека (`stack unwinding`)*
    - *Необработанные исключения и обработчики универсальных исключений*
  - Лекция 15 &emsp;<u>Современный стиль программированияв C++</u>
    - *`DRY`, `KISS`, `YAGNI`*
    - *Именование, Комментарии, Форматирование, Магические числа, `constexpr`*
    - *`nullptr`,`static_cast`, `const`, `uniform initialization`, `enum class`, `using`*
    - *`Style Guide`*
  - Лекция 16 &emsp;<u>Итоговая лекция</u>

&nbsp;

&nbsp;

- ### Лабораторные работы
  - [Лабораторная работа 0.1](https://iu5git.github.io/cpp/meta/lab-00_1.html) &emsp;<u>Настройка окружения</u>
  - [Лабораторная работа 0.2](https://iu5git.github.io/cpp/meta/lab-00_2.html) &emsp;<u>Настройка репозитория</u>
  - [Лабораторная работа 0.3](https://iu5git.github.io/cpp/meta/lab-00_3.html) &emsp;<u>Дебаггер и отладка приложения</u>
  - [Лабораторная работа 0.4](https://iu5git.github.io/cpp/meta/lab-00_4.html) &emsp;<u>CMake - часть 1</u>
  - [Лабораторная работа 1](https://iu5git.github.io/cpp/meta/lab-01.html) &emsp;&ensp;&ensp;<u>Часы</u>
  - [Лабораторная работа 2](https://iu5git.github.io/cpp/meta/lab-02.html) &emsp;&ensp;&ensp;<u>Программирование циклических алгоритмов</u>
  - [Лабораторная работа 3](https://iu5git.github.io/cpp/meta/lab-03.html) &emsp;&ensp;&ensp;<u>Нахождение корней нелинейного уравнения, многофайловые проекты</u>
  - [Лабораторная работа 4](https://iu5git.github.io/cpp/meta/lab-04.html) &emsp;&ensp;&ensp;<u>Сортировка одномерного числового массива</u>
  - [Лабораторная работа 5](https://iu5git.github.io/cpp/meta/lab-05.html) &emsp;&ensp;&ensp;<u>Шифрование, обработка символьных строк</u>
  - [Лабораторная работа 6](https://iu5git.github.io/cpp/meta/lab-06.html) &emsp;&ensp;&ensp;<u>Численное интегрирование функциии</u>
  - [Лабораторная работа 7](https://iu5git.github.io/cpp/meta/lab-07.html) &emsp;&ensp;&ensp;<u>Обработка и печать числовой матрицы</u>
  - [Лабораторная работа 8](https://iu5git.github.io/cpp/meta/lab-08.html) &emsp;&ensp;&ensp;<u>Ввод, сортировка и двоичный поиск в массиве структур</u>
  - [Лабораторная работа 9](https://iu5git.github.io/cpp/meta/lab-09.html) &emsp;&ensp;&ensp;<u>Вычисление обратной матрицы методом Гаусса-Жордана</u>

&nbsp;

- ### Домашняя работа
  - [Домашняя работа](https://iu5git.github.io/cpp/meta/homeWork.html) &emsp;<u>Освоение низкоуровнего программирования</u>

&nbsp;

&nbsp;

### [Style Guide](https://iu5git.github.io/cpp/Style%20Guide.html)

### [Правила сдачи лабораторных работ](https://iu5git.github.io/cpp/rules.html)

&nbsp;

&nbsp;

>### *Команда курса выражает благодарность за помощь в подготовке и обновлении данного курса*
>
>## *Евдокимову Арсению, выпускнику магистратуры кафедры ИУ5 МГТУ им. Н. Э. Баумана*
