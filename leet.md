# leet  
Transform plain text to a sort of leet
Th table below is used to perform the translation  

plain text | l33t
:---------:|:------:
    ' '    |  ''
    'a'    |  '4'
    'b'    |  '6'
    'c'    | '('
    'e'    | '3'
    'i'    | '!'
    'l'    | '1'
    'o'    | '0' 
    's'    | '5'
    't'    | '7'
    'z'    | '2'
      
 - __Author__: Benjamin Sientzoff 
 - __Version__: 0.1b 
 - __License__: GNU GPL V2 


## Functions


### def `char2leet(char)`
Macth a regular char to a 133t one according to the matching array  
:param char: plain character to convert  
:return: matching leet character

### def `leet2char(char)`
Macth a leet char to a plain one according to the matching array  
:param char: leet character to convert  
:return: matching plain character

### def `leet2plain(string)`
Transform a leet string to plein text  
:param string: leet string to convert  
:return: matching plain string

### def `plain2leet(string)`
Transform a string to sort of 133t (leet)  
:param string: plain string to convert  
:return: matching leet string