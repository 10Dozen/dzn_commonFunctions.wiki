**Supported:** `v1.4+`

# Overview

Settings File Markup Language (SFML) is YAML-like markup language which should allow to operate easy-to-read and easy-to-write settings files for mission's scripts/modules.

SFML is close to YAML, so you can use `.yml`/`.yaml` file extension and YAML highlight in your editor. From other side SFML is not YAML, and missing a number of it's features (e.g. aliases), but adding some SQF-specific stuff instead.

# Parsing modes 
SFML may be parsed by https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_parseSettingsFile function.

Function has 3 modes of parsing:
### LOAD_FILE 
Default mode. File will be loaded as is and then parsed by the function.

### PREPROCESS_FILE 
Before actual parsing, file will be preprocessed by Arma's preprocessor. 

Several differences you need to be aware of:
- All `#` chars should be escaped (e.g. commented by double slash `//#` or quoted), otherwise preprocessor error occurs
- Comments syntax is `// oneline comment` and `/* multiline comment */`
- It is allowed to use preprocessor commands (e.g. `#include`, `#define`) and macroses

### PARSE_LINE
Instead of file, you can parse line of comma separated key-value pairs. 
E.g. `name: John Doe, age: 25, roles: [Admin, GSO]` will be parsed into hashmap with keys `name`, `age`, `roles` and appropriate values - `John Doe` (string), `25` (number), `["Admin", "GSO"]` (array of strings).

Supported features: 
- Basic types: string, number, evaluation, code
- Oneliners: oneline array, oneline hashmap

Comments, references and multiline arrays/objects are not available.

# Syntax

## Comments

