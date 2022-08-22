**Supported:** `v1.4+`

# Overview

Settings File Markup Language (SFML) is YAML-like markup language which should allow to operate easy-to-read and easy-to-write settings files for mission's scripts/modules.

SFML is close to YAML, so you can use `.yml`/`.yaml` file extension and YAML highlight in your editor. From other side SFML is not YAML, and missing a number of it's features (e.g. aliases), but adding some SQF-specific stuff instead.

# Parsing modes 
SFML may be parsed by https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_parseSettingsFile function.

Function has 3 modes of parsing:
### LOAD_FILE 
Режим по умолчанию. Файл будет загружен без дополнительных преобразований и распаршен функцией в HashMap.

### PREPROCESS_FILE 
Файл будет загружен и пропущен через препроцессор Arma 3, а затем распаршен функцией.

Отличия следующие:
- Можно использовать комманды препроцессора (см. (BIKI)[https://community.bistudio.com/wiki/PreProcessor_Commands]) и макросы
- Препроцессор удаляет все отступы, поэтому для корректного парсинга отступы **должны** начинаться с символа `|` и затем следует нужное число пробелов.
- Все символы `#` вне кавычек будут обработаны препроцессором, поэтому их **нужно** убрать или закомментировать `//`
- Для комментариев следует использовать стиль SQF - `// ...` (однострочный) или `/* ... */` (многострочный)

<details>
  <summary>Пример SFML файла для режима PREPROCESS_FILE</summary>

  ```yaml
  // Подключаем свои макросы
  #include "MyDefines.hpp"

  // Задаем свой define
  #define MY_CONSTANT 155

  // Комментарий
  Timeout: 10 // Числовое значение

  Section 1:
  |    Display Name: Section One // Отступы в секции задаются с использованием символа |
  |    Amount: 10

  Array Section: // Массив, будет преобразован в [12.33, true, west]
  |    - 12.3
  |    - true 
  |    - MY_CONSTANT  // Используем свою константу заданную ранее

  
  ```
</details>


### PARSE_LINE
Instead of file, you can parse line of comma separated key-value pairs. 
E.g. `name: John Doe, age: 25, roles: [Admin, GSO]` will be parsed into hashmap with keys `name`, `age`, `roles` and appropriate values - `John Doe` (string), `25` (number), `["Admin", "GSO"]` (array of strings).

Supported: 
- Basic types: string, number, boolean, side, variable, evaluation, code, nil, null-type
- Oneline structures: oneline array, oneline hashmap

Comments, references and multiline arrays/objects are not available.

# Syntax

<details>
  <summary>Example</summary>

  ```yaml
  # Комментарий
  Timeout: 10 # Числовое значение

  Section 1: # Раздел/секция (будет преобразован в HashMap)
      Display Name: Section One
      Amount: 10

  Array Section: # Массив, будет преобразован в [12.33, true, west]
      - 12.3
      - true # Значение типа Boolean
      - west # Значение типа Side

  # Однострочные конструкции
  OnelineArray: [1,2,3]                # Однострочный массив
  OnelineHash: (name: John, age: 33)   # Однострочная HashMap
  
  ```
</details>

## Комментарии

```yaml
# Комментарий1 
Key: 123  # Комментарий2
```

Комментарий задается символом `#`. Этот и все последующие символы будут удалены при парсинге, поэтому можете смело использовать комментарии для пояснений к вашей структуре данных.

Доступен только однострочный комментарий.

Для того чтобы иметь возможность использовать символ `#` в качестве значения параметра, вы можете использовать:
- экранирующие символы `\` и `/`: `Key: \#\#\#` or `Key: /#/#/#` => `Key: ###`
- одинарные или двойные кавычки: `Key: "The # is a diez#` or `Key: 'The # is a diez'`
- разметку кода `{ ... }` или вычисления `` `...` ``: `Key: { MyArr # 0 }` или ``Key: `MyArr # 0` ``

## Отступы

```yaml
Section A:
    KeyA1: 1        # 4 пробела, вложено в Section A
    KeyA2.2: 2      # 4 пробела, вложено в Section A
    Section B:      # 4 пробела, вложено в Section A
        KeyB 1: 3   # 8 пробелов, вложено в Section B
        KeyB 2: 4   # 8 пробелов, вложено в Section B
```

**Отступы очень важны!**

Размер отступа (кол-во пробелов) определяет к какой секции относится текущее значение. Если вы хотите, чтобы значение было вложено в секцию - сделайте отступ в 4 пробела относительно секции. Если вы хотите, чтобы значение относилось к корню - не делайте отступов вовсе.


