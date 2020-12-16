Предполагается, что первый принтер уже подключен и доступен через веб-интерфейс [fluidd](https://github.com/cadriel/fluidd) с помощью [KIAUH](https://github.com/th33xitus/kiauh). Делать мы это будем неправильно, но максимально простыми средствами, доступными новичку в `linux`.

## Запускаем копию демона klipper

Cоздаём `/home/pi/printer2.cfg` с настройками клиппера для второго принтера.

Все команды запускаем от суперпользователя (чтобы им стать, надо сказать `sudo -s` в оболочке), если не указано обратное.

```bash
# Создаём файлы, необходимые для запуска сервиса Klipper
sed -e 's|/etc/default/klipper|/etc/default/klipper2|g' -e 's|/var/run/klipper.pid|/var/run/klipper2.pid|g' -e 's|NAME="klipper"|NAME="klipper2"|g' /etc/init.d/klipper > /etc/init.d/klipper2
sed -e 's|printer.cfg|printer2.cfg|g' -e 's|klippy.log|klippy2.log -I /tmp/printer2|g' -e 's|klippy_uds|klippy2_uds|g' /etc/default/klipper > /etc/default/klipper2

# Создаём файлы, необходимые для запуска сервиса Moonraker
sed -e 's|NAME="moonraker"|NAME="moonraker2"|g' -e 's|default/moonraker|default/moonraker2|g' -e 's|moonraker.pid|moonraker2.pid|g' /etc/init.d/moonraker > /etc/init.d/moonraker2

# Просим супервизор перечитать конфигурацию
systemctl daemon-reload

# Запускаем сервис Klipper для второго принтера
systemctl start klipper2

# Проверяем статус
systemctl status klipper2
```

В другом терминале желательно открыть журнал, чтобы убедиться, что всё в порядке:

```bash
tail  -F /tmp/klippy2.log 
```

## Запускаем копию moonraker



## nginx

Короче проще скрипт написать...