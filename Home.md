This page references http://inform-fiction.org/zmachine/standards/z1point1 to indicate what features need adding with which versions of story files to support.

Tasks by version:

# V4

* 1.1.4 (file size)
* 1.2.3 (packed address)
* 6.4 (routine calls)
* 6.4.1 (# of routine vars)
* 7.1.1.2 (prompt regarding filename)
* 7.2.1 (buffering defaults on)
* 8.7 (screen model)
* 10.5.3 (time input)
* 10.6 (individual chars)
* 11 (flags)
* 11.1.3.1 (interp version
* 12.2 (object table size)
* 12.3.2 (object table)
* 12.4.2 (property table size)
* 13.4 (dictionary)
* show_status should be a nop

# V5

* 3.5.5 (alphabet table)
* 3.8.5.2 (unicode table)
* 4.3 (extended form instructions)
* 5.1.2 (0 defaults in routine)
* 6.1.4 (clear bit on save state)
* 6.4 (routine calls)
* 7.6 (file access)
* 8.1 (fixed pitch deprecated)
* 8.1.1 (font width/height written)
* 8.1.5.1 (clear bit)
* 8.3 (foreground/background color)
* 8.4.2 (unit size)
* 9.1.1 (sound effect flag)
* 9.4.3 (sound effect repeat)
* 10.3 (mouse support)
* 10.5.2.1 (terminating characters)

# V6+

* 3.8.2.2, 3.8.2.3 (tab, sentence space)
* 1.1.4 (file size)
* 1.2.3 (packed address)
* 3.8.6 (menu clicks)
* 5.4 (main routine)
* 6.4 (routine calls)
* 7.1.1.1 (read opcode)
* 7.2.2 (buffer flag per window)
* 8.1.1 (font width/height written)
* 8.3 (foreground/background color)
* 8.3.1 (additional colors)
* 8.3.2 (colors)
* 8.3.6 (Transparent color)
* 8.8 (screen model)
* 9.1.1 (sound effect flag)
* 10.3.3 (mouse)
* 10.3.4 (mouse)
* 10.4 (menu)
* 11.1.3 (interpreter number matters)

# Opcodes

## V4
* call_2s routine arg1 -> (result)
* call_1s routine -> (result)
* 0OP:181
* 0OP:182
* call_vs routine ...0 to 3 args... -> (result)
* VAR:228
* call_vs2 routine ...0 to 7 args... -> (result)
* erase_window window
* erase_line value
* set_cursor line column
* get_cursor array
* set_text_style style
* buffer_mode flag
* read_char 1 time routine -> (result)
* scan_table x table len form -> (result)

## V5
* call_2n routine arg1
* set_colour foreground background
* throw value stack-frame
* call_1n routine
* 0OP:181
* 0OP:182
*  0OP:185
* piracy ?(label)
* VAR:228
* VAR:243
* VAR:245
* VAR:248-VAR:255
* EXT optcodes

## V6

* set_colour foreground background window
* VAR:233
* erase_line pixels
* set_cursor line column window
* EXT optcodes