# RPG Character Creator

A Python lab implementation (`create_character`) that validates an RPG character's name and starting stats, then formats `STR`, `INT`, and `CHA` into a 10-dot visual status block[span_1](start_span)[span_1](end_span).

## Validation Rules
- **Name:** Must be a non-empty `str`, at most 10 characters long, and contain no spaces.
- **Stats (`strength`, `intelligence`, `charisma`):** Must be integers (not booleans), each between `1` and `4` inclusive, and sum to `7`.

## Example Output
Calling `create_character('ren', 4, 2, 1)` returns:

```text
ren
STR ●●●●○○○○○○
INT ●●○○○○○○○○
CHA ●○○○○○○○○○
```

## Usage
Import or run `character_creator.py` with Python:

```bash
python character_creator.py
```
