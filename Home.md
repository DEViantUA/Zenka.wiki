# Documentation for Data Models

## Overview
This document provides an overview of the data models used in the project, including their attributes, relationships, and functions.

---

## **ICON_PROPS**
A dictionary mapping stat property IDs to corresponding icon URLs.

---

## **Functions**

### **weapon_main(jsons_data: dict, level: int, asc: int, v: int) -> int**
Calculates the main weapon stat value.
- **Parameters:**
  - `jsons_data`: Dictionary containing weapon and level data.
  - `level`: Weapon level.
  - `asc`: Ascension level.
  - `v`: Weapon ID.
- **Returns:** Main stat value as an integer.

### **weapon_sub(jsons_data: dict, asc: int, v: int) -> int**
Calculates the sub weapon stat value.
- **Parameters:**
  - `jsons_data`: Dictionary containing weapon data.
  - `asc`: Ascension level.
  - `v`: Weapon ID.
- **Returns:** Sub stat value as an integer.

## **Models**

### **CharacterDataHoYo**
Representation of character data.
- **Attributes:**
  - `name`: Character name.
  - `link`: Character profile link.
  - `id`: Character ID.
  - `faction`: Character faction.
  - `type`: Character type.
  - `element`: Character element.

### **Stat**
Representation of a stat with value and formatting.
- **Attributes:**
  - `id`: Stat ID.
  - `key`: Stat key.
  - `name`: Stat name.
  - `value`: Numeric value.
  - `icon`: Icon URL.
  - `format`: Formatting string.
  - `base`: Base stat value.
  - `add`: Additional stat value.
- **Methods:**
  - `get_value(base: bool = False, add: bool = False) -> str`: Returns formatted stat value.

### **WeaponData**
Representation of weapon data.
- **Attributes:**
  - `id`: Weapon ID.
  - `uid`: Unique weapon ID.
  - `name`: Weapon name.
  - `rarity`: Weapon rarity.
  - `level`: Weapon level.
  - `cons`: Upgrade level.
  - `icon`: Weapon icon URL.
  - `professio`: Weapon profession.
  - `main`: Main stat.
  - `sub`: Sub stat.
  - `asc`: Ascension level.

### **Equipment**
Representation of equipped items.
- **Attributes:**
  - `id`: Equipment ID.
  - `uid`: Unique equipment ID.
  - `rarity`: Equipment rarity.
  - `icon`: Equipment icon.
  - `level`: Equipment level.
  - `break_level`: Equipment break level.
  - `max_level`: Maximum level.
  - `avalibale`: Availability status.
  - `locked`: Lock status.
  - `trash`: Trash status.
  - `main`: Main properties.
  - `sub`: Sub properties.
  - `sets`: Equipment set information.

### **Character**
Representation of a game character.
- **Attributes:**
  - `id`: Character ID.
  - `name`: Character name.
  - `icon`: Character icon.
  - `element`: Character element.
  - `faction`: Character faction.
  - `profession`: Character profession.
  - `rarity`: Character rarity.
  - `color`: Character colors.
  - `level`: Character level.
  - `max_level`: Maximum promotion level.
  - `skills`: List of skill levels.
  - `core_skill`: Core skill enhancement.
  - `cinema`: Talent toggle list.
  - `weapon`: Equipped weapon.
  - `equippe`: List of equipped items.
  - `stats`: Character stats.
  - `reward`: List of claimed rewards.

### **ZenkaApi**
API representation for retrieving player and character data.
- **Attributes:**
  - `player`: Player profile details.
  - `character_info`: Character showcase details.
- **Methods:**
  - `__init__(jsons_data: Dict, lang: str, **data)`: Initializes data by mapping IDs to names and icons.

---

This documentation serves as a reference for understanding the structure and relationships of the data models used in the project.

