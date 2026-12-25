Учебный скрипт на Python, который определяет текущую ОС, собирает параметры внутри нее и записывает результат в JSON-файл.

Для чего необходим?

1. Определяет, на какой ОС запущен код (Linux, macOS, Windows)
2. Собирает набор параметров про ОС, железо и окружение Python
3. Сохраняет все в файле JSON
4. Печатает то же самое в консоль

Для запуска необходимо иметь версию Python 3.8 или новее, а так же подключить библиотеку psutil (`pip install psutil`). После запуска рядом со скриптом появится файл JSON — `Answer my os.json`.

Собираемые параметры:

i. Название системы (`platform.system()`)
ii. Версия релиза/ядра (`platform.release()`)
iii. Подробная версия (`platform.version()`)
iv. Архитектура процессора (`platform.machine()`)
v. Имя компьютера в сети (`socket.gethostname()`)
vi. Кто залогинен на данный момент (`getpass.getuser()`)
vii. Версия питона (`platform.python_version()`)
viii. Модель процессора (`platform.processor()`)
ix. Количество логических ядер (`psutil.cpu_count()`)
x. Количество физических ядер (`psutil.cpu_count(logical=False)`)
xi. Количество оперативки в гигабайтах (`psutil.virtual_memory().total`)
xii. MAC-адрес в привычном виде (`uuid.getnode()`)
