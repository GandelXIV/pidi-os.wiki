# Lib/ Documentation
## string.h <br />
- **`uint strlen(char\* string)`**  <br/>
    Get string length.
- **`void strcpy(char\* destination, char\* source)`** <br/>
   Copy `source` string over `destination` string. <br/>
    **WARNING:** If the destination string is shorter than the source string, the function will overwrite data after it! -> Buffer Overflow <br />
- **`bool strcmp(char\* string_a, char\* string_b)`** <br/>
   Returns true (0x01) if strings are the same; returns false (0x00) if strings are not the same. <br/>
- **`void stradd(char\* base, char\* extension`** <br/>
   Appends the `extension` to the `base`. <br/>
   **WARNING:** Overwrites data located after `base` ! -> Buffer Overflow
- **`void strcls(char\* string)`** <br/>
   Clears string by overwriting all `chars` in `string` with `0x00`. 
- **`void strupp(char\* string)`** <br/>
   Converts all lower-case characters to upper case. <br/>
   Example: `strupp("f0o 4 b@r") -> "F0O 4 B@R"` <br/>