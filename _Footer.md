# Introduction to Vim!

⚡ My Vim notes - written in markdown

## Section 1.1: Moving The Cursor

To move the cursor, press the `h`,`j`,`k`,`l` keys as indicated.

`h` moves left\
`j` moves down\
`k` moves up\
`l` moves right

## Section 1.2: Existing Vim

`:q! <Enter>` exits the editor, discarding any changes you have made

## Section 1.3: Text Editing - Deletion

`x` deletes the character under the cursor

## Section 1.4: Text Editing - Appending

`A` inserts text at the end of the line

## Section 1.5: Editing a File

`:wq <ENTER>` saves the file and exits the editor

## Section 1 Summary

1. The cursor is moved using either the arrow keys or the `hjkl` keys.\
       `h` (left)       `j` (down)       `k` (up)       `l` (right)

2. To start Vim from the shell prompt type:  `vim FILENAME <ENTER>`

3. To exit Vim type:     `<ESC>   :q!   <ENTER>`  to trash all changes.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; OR type:     `<ESC>   :wq   <ENTER>`  to save the changes.

4. To delete the character at the cursor type:  `x`

  5. To insert or append text type:\
         `i`   type inserted text   `<ESC>`         insert before the cursor\
         `A`   type appended text   `<ESC>`         append after the line

Note: Pressing `<ESC>` will place you in Normal mode or will cancel
      an unwanted and partially completed command.

