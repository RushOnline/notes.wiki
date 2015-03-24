1. Качаем [Zint Studio](https://github.com/downloads/zint/zint/Setup_Zint_2.4.3.0.exe) (FOSS, Cross-Platform)
2. Устанавливаем
3. Запускаем с командной строки следующим образом:

```bash
"C:\Program Files\Zint\zint" -b 58 -o EXAMPLE.png -d "EXAMPLE"
```

Тип генерируемого кода можно менять, меня аргумент опции -b (см. [руководство](http://www.zint.org.uk/manuals/zintuserguide.html), 4.3 Selecting barcode type). Все остальные настройки тоже в том же руководстве.