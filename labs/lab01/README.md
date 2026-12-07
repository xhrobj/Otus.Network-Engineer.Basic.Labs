# Lab 01. Базовая настройка коммутатора

Первоначальная настройка Cisco Catalyst 2960: исследование конфигурации по умолчанию, настройка интерфейса управления и проверка локального и удаленного доступа к устройству.

[lab01.pkt](lab01.pkt) · [Задание (PDF)](task.pdf) · [Учебные материалы (PDF)](lesson02.pdf)

## Топология

![Топология сети](images/topology.png)

| Устройство | Модель / тип | Назначение |
| --- | --- | --- |
| S1 | Cisco Catalyst WS-C2960-24TT-L | Коммутатор L2 |
| PC-A | PC | Рабочая станция администратора |

| Соединение | Интерфейс S1 | Интерфейс PC-A |
| --- | --- | --- |
| Console | Console | RS-232 |
| Ethernet | FastEthernet0/6 | FastEthernet0 |

## Таблица адресации

IPv4-адресация устройств:

| Устройство | Интерфейс | IPv4-адрес / префикс |
| --- | --- | --- |
| S1 | VLAN 1 (SVI) | `192.168.1.2/24` |
| PC-A | NIC | `192.168.1.10/24` |

## Часть 1. Проверка конфигурации коммутатора по умолчанию

### 1.1. Создание сети

#### 1.1.a. Подключение устройств

В Packet Tracer созданы коммутатор Catalyst 2960 и рабочая станция. Для первоначальной настройки используется консольный кабель между портами Console коммутатора и RS-232 компьютера. Ethernet-кабель на данном этапе не подключен.

#### 1.1.b. Установление консольного соединения

Подключение выполнено через `Desktop → Terminal` на PC-A.

В исходной конфигурации отсутствуют управляющий IP-адрес и настройки удаленного доступа. Поэтому подключение по Telnet или SSH невозможно. Консольное подключение (out-of-band management) позволяет выполнить первоначальную настройку независимо от IP-адресации сети.

### 1.2. Исследование конфигурации

#### 1.2.a. Проверка исходного состояния

Для перехода в привилегированный режим EXEC и просмотра текущей конфигурации используются команды:

```text
Switch>enable
Switch#show running-config
```

Текущая конфигурация содержит настройки IOS по умолчанию. Пользовательские пароли и IP-адреса не настроены.

#### 1.2.b. Исследование текущей конфигурации

По результатам анализа `show running-config` установлено:

| Параметр | Количество | Диапазон |
| --- | ---: | --- |
| FastEthernet | 24 | Fa0/1-Fa0/24 |
| GigabitEthernet | 2 | Gi0/1-Gi0/2 |
| VTY | 16 | 0-15 |
| Console | 1 | 0 |

В конфигурации присутствуют два типа терминальных линий: CON (Console) - для локального управления через консольный порт, и VTY (Virtual Teletype) - для удаленных терминальных сессий по Telnet или SSH.

В конфигурации по умолчанию линии VTY представлены двумя группами: `0-4` и `5-15`. Параметры доступа можно настраивать для всех линий одновременно, для произвольного диапазона или для отдельной линии.

#### 1.2.c. Исследование загрузочной конфигурации

```text
Switch#show startup-config
startup-config is not present
```

Загрузочная конфигурация (`startup-config`) отсутствует: настройки еще не сохранялись в энергонезависимую память (NVRAM). Текущая конфигурация (`running-config`) сформирована при загрузке устройства и находится в RAM.

#### 1.2.d. Исследование SVI VLAN 1

Для исследования VLAN и состояния интерфейсов использованы команды `show vlan brief` и `show ip interface brief`.

Фрагмент вывода `show ip interface brief`:

```text
Switch#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
...
Vlan1                  unassigned      YES manual administratively down down
```

| Параметр | Значение |
| --- | --- |
| VLAN 1 | `active` |
| Порты VLAN 1 | Fa0/1-Fa0/24, Gi0/1-Gi0/2 |
| IP-адрес SVI | Не назначен (`unassigned`) |
| Status | `administratively down` |
| Protocol | `down` |

VLAN 1 существует и активен, однако связанный с ним логический интерфейс SVI административно отключен. Активность VLAN и состояние SVI - разные параметры.

#### 1.2.e. Исследование IP-свойств SVI

```text
Switch#show ip interface vlan 1
Vlan1 is administratively down, line protocol is down
  Internet protocol processing disabled
```

IPv4-адрес не назначен, обработка IPv4 на SVI отключена.

#### 1.2.f. Подключение Ethernet и повторная проверка SVI

PC-A подключен к интерфейсу FastEthernet0/6 коммутатора. После установления соединения выполнена повторная проверка IP-свойств SVI:

```text
Switch#
%LINK-5-CHANGED: Interface FastEthernet0/6, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/6, changed state to up

Switch#show ip interface vlan 1
Vlan1 is administratively down, line protocol is down
  Internet protocol processing disabled
```

FastEthernet0/6 перешел в состояние `up/up`. Состояние SVI не изменилось: подключение Ethernet-кабеля не активирует административно отключенный интерфейс.

#### 1.2.g. Исследование версии Cisco IOS

По результатам выполнения `show version`:

| Параметр | Значение |
| --- | --- |
| Версия Cisco IOS | 15.0(2)SE4 |
| Набор функций | LAN Base K9 |
| Образ IOS (по `show version`) | `flash:c2960-lanbasek9-mz.150-2.SE4.bin` |
| Версия Boot Loader | 12.2(25r)FX |
| RAM (по `show version`) | 64 МиБ |
| NVRAM | 64 КиБ, эмулируется во Flash |

❗ В журнале загрузки Boot Loader сообщает `21039K bytes of memory`, а вывод `show version` содержит `65536K bytes of memory` (64 МиБ). В таблице приведено значение из `show version`.

#### 1.2.h. Исследование интерфейса FastEthernet0/6

Фрагменты вывода команды `show interface f0/6`:

```text
Switch#show interface f0/6
FastEthernet0/6 is up, line protocol is up (connected)

...

  Full-duplex, 100Mb/s
```

Интерфейс включен (`up/up`). Для включения административно отключенного интерфейса используется команда `no shutdown` в режиме конфигурирования интерфейса.

#### 1.2.i. Исследование Flash-памяти

По результатам выполнения `show flash`:

| Параметр | Объем, байт |
| --- | ---: |
| Всего | 64 016 384 |
| Занято | 4 670 455 |
| Свободно | 59 345 929 |

Во Flash находится только образ Cisco IOS `2960-lanbasek9-mz.150-2.SE4.bin`.

📄 Журнал выполнения команд (часть 1): [S1](logs/part1-s1.txt)

## Часть 2. Настройка базовых параметров сетевых устройств

### 2.1. Настройка коммутатора S1

#### 2.1.a. Базовые параметры устройства

```text
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#no ip domain-lookup
Switch(config)#hostname S1
S1(config)#service password-encryption
S1(config)#enable secret class
S1(config)#banner motd = 
Enter TEXT message.  End with the character '='.
        .__       .__           ____ 
  _____ |__| _____|  |__   ____/_   |
 /     \|  |/  ___/  |  \_/ __ \|   |
|  Y Y  \  |\___ \|   Y  \  ___/|   |
|__|_|  /__/____  >___|  /\___  >___|
      \/        \/     \/     \/     
=
```

Задано имя коммутатора `S1`, отключено DNS-разрешение имен, включена автоматическая обфускация открытых паролей, установлен пароль привилегированного режима EXEC и настроен баннер MOTD.

#### 2.1.b. Настройка SVI VLAN 1

```text
S1(config)#interface vlan 1
S1(config-if)#ip address 192.168.1.2 255.255.255.0
S1(config-if)#no shutdown

S1(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up

S1(config-if)#exit
```

Интерфейсу VLAN 1 назначен IP-адрес `192.168.1.2/24`, выполнена команда `no shutdown`. Работоспособность SVI проверяется в части 3.

#### 2.1.c. Настройка консольного доступа

```text
S1(config)#line console 0
S1(config-line)#loggin synchronous
S1(config-line)#password cisco
S1(config-line)#login
S1(config-line)#exit
```

Настроена парольная аутентификация на консольной линии и синхронный вывод системных сообщений.

#### 2.1.d. Настройка удаленного доступа по Telnet

```text
S1(config)#line vty 0 15
S1(config-line)#logging synchronous
S1(config-line)#password cisco
S1(config-line)#login
S1(config-line)#transport input telnet
S1(config-line)#exit
S1(config)#end
S1#
%SYS-5-CONFIG_I: Configured from console by console

S1#
```

Для всех 16 линий VTY настроена парольная аутентификация и разрешены входящие подключения только по Telnet.

**Для чего нужна команда `login`?**

Команда `login` включает проверку пароля при подключении к терминальной линии. Пароль задается командой `password`. Если проверка включена, но пароль не задан, подключение не допускается.

### 2.2. Настройка IP-адреса PC-A

В `Desktop → IP Configuration` настроены параметры IPv4-интерфейса рабочей станции. По результатам выполнения `ipconfig`:

| Параметр | Значение |
| --- | --- |
| Интерфейс | FastEthernet0 |
| IPv4-адрес | `192.168.1.10` |
| Маска подсети | `255.255.255.0` |
| Шлюз по умолчанию | Не задан (`0.0.0.0`) |

📄 Журналы выполнения команд (часть 2): [S1](logs/part2-s1.txt) · [PC-A](logs/part2-pc-a.txt)

## Часть 3. Проверка сетевых подключений

### 3.1. Проверка конфигурации коммутатора

Через консольное подключение выполнена команда `show running-config`. Проверены имя устройства, настройки SVI, пароли, баннер MOTD и параметры консольного и удаленного доступа.

Фрагмент вывода `show ip interface brief`:

```text
S1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
...
FastEthernet0/6        unassigned      YES manual up                    up 
...
Vlan1                  192.168.1.2     YES manual up                    up
```

Интерфейсы FastEthernet0/6 и VLAN 1 находятся в состоянии `up/up`. IP-адрес SVI соответствует таблице адресации.

### 3.2. Проверка IP-связности

#### 3.2.a. Проверка собственного IP-адреса PC-A

На PC-A выполнена команда `ping 192.168.1.10`. Получены ответы на все четыре эхо-запроса, потери отсутствуют.

#### 3.2.b. Проверка доступности SVI коммутатора

На PC-A выполнена команда `ping 192.168.1.2`.

| Адрес назначения | Отправлено | Получено | Потери |
| --- | ---: | ---: | ---: |
| `192.168.1.10` (PC-A) | 4 | 4 | 0% |
| `192.168.1.2` (S1) | 4 | 4 | 0% |

IP-связность между PC-A и коммутатором подтверждена.

### 3.3. Проверка удаленного управления по Telnet

С PC-A установлено подключение к IP-адресу SVI коммутатора. После отображения баннера MOTD выполнена парольная аутентификация и переход в привилегированный режим EXEC.

```text
C:\>telnet 192.168.1.2
Trying 192.168.1.2 ...Open
...
User Access Verification

Password: 
S1>enable
Password: 
```

Через сеанс Telnet выполнено сохранение конфигурации:

```text
S1#copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
[OK]
```

Команда `show startup-config` подтвердила наличие загрузочной конфигурации. Ее содержимое совпадает с `running-config`.

Сеанс Telnet завершен:

```text
S1#exit

[Connection to 192.168.1.2 closed by foreign host]
C:\>
```

📄 Журналы выполнения команд (часть 3): [S1](logs/part3-s1.txt) · [PC-A](logs/part3-pc-a.txt)

## Контрольные вопросы

**1. Зачем необходимо настраивать пароль VTY для коммутатора?**

Для предотвращения несанкционированного удаленного доступа к устройству.

**2. Что нужно сделать, чтобы пароли не отправлялись в незашифрованном виде?**

Использовать SSH вместо Telnet. SSH обеспечивает шифрование передаваемых данных, включая учетные данные пользователя.

## Результаты

Выполнена базовая настройка коммутатора Cisco Catalyst 2960. Настроены интерфейс управления, консольная и удаленная парольная аутентификация. Подтверждены IP-связность и доступ по Telnet. Конфигурация сохранена в энергонезависимой памяти.
