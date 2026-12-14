
using System;

class Program
{
    // 1. Сортировка выбором
    static void SelectionSort(int[] a)
    {
        int totalComparisons = 0;

        Console.WriteLine("=== СОРТИРОВКА ВЫБОРОМ ===");
        Console.WriteLine("Проход | Индекс минимума | Массив после обмена | Сравнения");

        for (int i = 0; i < a.Length - 1; i++)
        {
            int minIndex = i;
            int comparisons = 0;

            for (int j = i + 1; j < a.Length; j++)
            {
                comparisons++;
                totalComparisons++;

                if (a[j] < a[minIndex])
                    minIndex = j;
            }

            int temp = a[i];
            a[i] = a[minIndex];
            a[minIndex] = temp;

            Console.WriteLine(
                $"{i} | {minIndex} | {string.Join(", ", a)} | {comparisons}"
            );
        }

        Console.WriteLine("Всего сравнений: " + totalComparisons);
        Console.WriteLine();
    }

    // 2. Сортировка вставками
    static void InsertionSort(int[] a)
    {
        int totalShifts = 0;

        Console.WriteLine("=== СОРТИРОВКА ВСТАВКАМИ ===");
        Console.WriteLine("i | key | Сдвиги | Массив после вставки");

        for (int i = 1; i < a.Length; i++)
        {
            int key = a[i];
            int j = i - 1;
            int shifts = 0;

            while (j >= 0 && a[j] > key)
            {
                a[j + 1] = a[j];
                j--;
                shifts++;
                totalShifts++;
            }

            a[j + 1] = key;

            Console.WriteLine(
                $"{i} | {key} | {shifts} | {string.Join(", ", a)}"
            );
        }

        Console.WriteLine("Всего сдвигов: " + totalShifts);

        // Проверка сравнений на отсортированном массиве
        int[] sorted = { 1, 2, 3, 4 };
        int comparisons = 0;

        for (int i = 1; i < sorted.Length; i++)
        {
            comparisons++;

            int key = sorted[i];
            int j = i - 1;

            while (j >= 0 && sorted[j] > key)
            {
                comparisons++;
                sorted[j + 1] = sorted[j];
                j--;
            }
        }

        Console.WriteLine(
            "Сравнений на отсортированном массиве: " + comparisons
        );

        Console.WriteLine();
    }

    // 3. Бинарный поиск
    static int BinarySearch(int[] a, int x)
    {
        int lo = 0;
        int hi = a.Length - 1;
        int step = 1;

        Console.WriteLine("Шаг | lo | hi | mid | a[mid] | Решение");

        while (lo <= hi)
        {
            int mid = lo + (hi - lo) / 2;

            Console.Write(
                $"{step} | {lo} | {hi} | {mid} | {a[mid]} | "
            );

            if (a[mid] == x)
            {
                Console.WriteLine("Найдено!");
                return mid;
            }
            else if (a[mid] < x)
            {
                Console.WriteLine("Ищем справа");
                lo = mid + 1;
            }
            else
            {
                Console.WriteLine("Ищем слева");
                hi = mid - 1;
            }

            step++;
        }

        Console.WriteLine("Элемент не найден.");
        return -1;
    }

    // Поиск первого элемента >= x
    static int LowerBound(int[] a, int x)
    {
        int lo = 0;
        int hi = a.Length;

        while (lo < hi)
        {
            int mid = lo + (hi - lo) / 2;

            if (a[mid] < x)
                lo = mid + 1;
            else
                hi = mid;
        }

        return lo;
    }

    static void Main()
    {
        // Задание 1
        int[] a1 = { 5, 2, 9, 1, 7 };
        SelectionSort(a1);

        // Задание 2
        int[] a2 = { 4, 3, 2, 1 };
        InsertionSort(a2);

        // Задание 3
        int[] a3 = { 1, 3, 5, 7, 9, 11, 13 };

        Console.WriteLine("=== БИНАРНЫЙ ПОИСК: x = 7 ===");
        int result1 = BinarySearch(a3, 7);
        Console.WriteLine("Индекс: " + result1);

        Console.WriteLine();

        Console.WriteLine("=== БИНАРНЫЙ ПОИСК: x = 6 ===");
        int result2 = BinarySearch(a3, 6);
        Console.WriteLine("Индекс: " + result2);
        Console.WriteLine("LowerBound(6): " + LowerBound(a3, 6));
    }
}
