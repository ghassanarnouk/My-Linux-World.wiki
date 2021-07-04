# Introduction to Vim!

⚡ My Vim notes - written in markdown

## Table of Contents

Section 1.1: [Moving The Cursor](https://github.com/ghassanarnouk/My-Linux-World/wiki/Vim#section-11-moving-the-cursor)\
Section 1.2: [Exiting Vim](https://github.com/ghassanarnouk/My-Linux-World/wiki/Vim#section-12-existing-vim)\
Section 1.3: [Text Editing - Deletion](https://github.com/ghassanarnouk/My-Linux-World/wiki/Vim#section-13-text-editing---deletion)\
Section 1.4: [Text Editing - Appending](https://github.com/ghassanarnouk/My-Linux-World/wiki/Vim#section-14-text-editing---appending)\
Section 1.5: [Editing a File](https://github.com/ghassanarnouk/My-Linux-World/wiki/Vim#section-15-editing-a-file)\
[Section 1 Summary](https://github.com/ghassanarnouk/My-Linux-World/wiki/Vim#section-1-summary)\
Section 2.1: [Deletion Commands]()

## Section 1.1: Moving The Cursor

To move the cursor, press the `h`,`j`,`k`,`l` keys as indicated.

`h` moves left\
`j` moves down\
`k` moves up\
`l` moves right

## Section 1.2: Existing Vim

`:q! <Enter>` exits the editor, discarding any changes you have made

## Section 1.3: Text Editing - Deletion

`x` deletes the character under the cursor\
`s` deletes the character under the cursor and switches to insert mode

## Section 1.4: Text Editing - Appending

`i` inserts text before the cursor\
`I` inserts text before the line\
`a` appends text after the cursor\
`A` appends text after the line

## Section 1.5: Editing a File

`:w <ENTER>` saves the file\
`:wq <ENTER>` saves the file and exits the editor

## Section 1 Summary

1. The cursor is moved using either the arrow keys or the `hjkl` keys.\
       `h` (left)       `j` (down)       `k` (up)       `l` (right)

2. To start Vim from the shell prompt type:  `vim FILENAME <ENTER>`

3. To exit Vim type:     `<ESC>   :q!   <ENTER>`  to trash all changes.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; OR type:     `<ESC>   :wq   <ENTER>`  to save the changes.

4. To delete the character at the cursor type:  `x`\
&nbsp;&nbsp;&nbsp; To delete the character at the cursor and switch to insert mode type: s\

5. To insert or append text type:\
       `i`   types inserted text   `<ESC>`         insert before the cursor\
       `A`   types appended text   `<ESC>`         append after the line

6. To save all changes type:     `<ESC>   :w   <ENTER>`  to save without existing Vim.\

Note: Pressing `<ESC>` will place you in Normal mode or will cancel an unwanted and partially completed command.

