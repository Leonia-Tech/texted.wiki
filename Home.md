TextEd is a command-line text editor for Linux, inspired by the command-line editor [ed](https://en.wikipedia.org/wiki/Ed_(text_editor)), but with a simpler and more intuitive interface. It can be installed via the packages available in the various releases or by following the instructions for installing it available in the README.
Once correctly installed, TextEd can be launched with the command:
```bash
texted
```
If you do not specify a file name to open, `a.txt` will be assumed by default. To open a file, type its name after the command `texted`.

Once in the editor you will be presented with a similar screen:\

![TextEd](https://i.ibb.co/PjwgnsK/image.png)

At the top we find a yellow sign welcoming us, informing us which version of the software we are using. On the next line, a text indicates the name of the file and the current line selected.
The green colour indicates that we have permission to write to and read from the file.
From here we can enter commands to start writing and editing our file.

Typing the command `i` will enter insert mode, a mode that allows us to enter text until we press the esc key. To exit you must press enter after typing the esc key. What we have written is saved in memory until we perform a write operation.
Note that if the file was not empty, what we have written will be concatenated with what was already written, without the program inserting spaces or newlines.

![Insert mode](https://i.ibb.co/HF01d0W/image.png)
