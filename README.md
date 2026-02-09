# Python Dictionary Demo

This repository contains a simple Python script demonstrating the use of dictionaries and conditional logic.

## Project Overview

The `Dictionary.py` script showcases how to define a dictionary of key-value pairs (representing countries and their capitals) and perform a safe lookup using the `.get()` method.

### Key Concepts
- **Dictionaries**: Storing data in key-value pairs.
- **Lookup Methods**: Using `.get()` to safely access dictionary values.
- **Control Flow**: Using `if/else` statements to handle existing vs. non-existing keys.

## Visual Logic Flow


```mermaid
graph TD
    A[Start] --> B[Define Dictionary 'capitals']
    B --> C{Key 'Japan' exists?}
    C -- Yes --> D[Print 'The capital exists']
    C -- No --> E[Print 'The capital does not exist']
    D --> F[End]
    E --> F
```


## Code Structure

The script defines a dictionary `capitals` with four entries:
- RSA -> Pretoria
- Nambia -> Windhoek
- Botswana -> Gaborone
- Mozambique -> Maputo

It then attempts to retrieve the value for the key "Japan". Based on the result, it prints whether the capital exists in the dictionary.

## Usage

To run the script, ensure you have Python installed and execute:

```bash
python Dictionary.py
```

## Author

Created by nqobile-x
