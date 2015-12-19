Welcome to the PythonYard wiki!

### List of items and purpose

#### `pwdgenerator.py`([[wiki|pwdgenerator.md]])

Original design to be a passwords generator, it
actually randomly choose two words (a descriptive and a noum), then it prints
the selection to the standard output. Finally, the program create a sort of leet
string usable as a password. The words used are stored in a JSON file (see next
point).

#### `words.json`

Store words in two categories, descriptive ones and noums.

#### `leet.py` ([[wiki|leet.md]])

Module to play with a sort of leet (1337) language. See
 [[leet module wiki page | leet]].

#### `pwdmeter.py`([[wiki|pwdmeter.md]])

Compute passwords strength. It's only a _toy_ program. More tests and some improvement have to be done to be truly safe.

#### `input2json.py`

Read data from standard input and store it to a JSON file. 
The main goal is to provide a way to read huge file like dictionaries and store all the words into a JSON file to use it for passwords generation for instance.  
__Under heavy development.__

More fun to come...
