using System;

class Program
{
    static void Main()
    {
        Console.Write("Введите n: ");
        int n = int.Parse(Console.ReadLine()); // При вводе 5
        int f = 1;

        for (int i = 1; i <= n; i++)
        {
            f = f * i;
            Console.WriteLine($"Итерация {i}: i = {i}, f = {f}");
        }

        Console.WriteLine($"Результат: {f}");
    }
}



using System;

class Program
{
    static void Main()
    {
        int x = 3;
        int k = 0;

        while (x < 100)
        {
            x = x * 2;
            k = k + 1;
            Console.WriteLine($"Итерация {k}: x = {x}, k = {k}");
        }

        Console.WriteLine($"Результат: x = {x}, k = {k}");
    }
}
