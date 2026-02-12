# LinuxServersExersice-16-Find-command

## 1. how to find file by name?

The option you use with the find command is `-name "[filename]"`

<img width="277" height="85" alt="image" src="https://github.com/user-attachments/assets/81d2bf96-40fd-46c6-9621-6b2fe97b3338" />


## 2. how to find a partial name.

To find a partial name you use the command `-name "*[partial name]"` and add a `*` in front or behind or both to indicate that the name continiues in that direction.

Note that when you are in the root directory you need to provide the absolute path. when in the home directory you can simply put `$ find docs -name "*.txt`

<img width="379" height="156" alt="image" src="https://github.com/user-attachments/assets/bb732066-4662-4c9e-995f-ff5508eb611c" />

## 3. finding empty files and direcotries

In order to find empty files and directories we can use the option `-empty`.

<img width="530" height="204" alt="image" src="https://github.com/user-attachments/assets/4ba6b5d9-aa22-4772-ba62-c20b4e804254" />

## 4. How to find files with perms

When you want to find a file with certain perms you can use `-perm` and perferably use numbers so in this example it would be `find ~/ -perm "664"`

<img width="806" height="1165" alt="image" src="https://github.com/user-attachments/assets/0ba3cc3f-e112-47fd-9bcf-173369f4269e" />

## 5. how to remove a file with confirmation

To accomplish this we need to use the `-exec` feature as it allows us to use commands after the find command. this is the general syntax `-exec [command] [modifyer] {} \;` the `{}` tells find to replace that spot with whatever it pulls. if we use `rm` to delete we can use `-i` to be shure that it acutally deletes as it asks for confirmation first.

<img width="654" height="307" alt="image" src="https://github.com/user-attachments/assets/d082ee39-561f-453c-b540-4271babc9e18" />

## 6. find . -type d

lets brake down this command.

`find` this is the base command

`.` This means search from our current location

`-type` This indicates for find to search for a specifc type of file or folder

`d` this defines the type as directory

so if we put it to gether we get "find from here all directories"

## 7. how to find based on date modifyed

To find all files modified in the last x days you can use the `-mtime` option. Here is the syntax where x is the days since modified `-mtime -x`

<img width="580" height="356" alt="image" src="https://github.com/user-attachments/assets/4a073de9-15ee-4742-b441-0c23d322c418" />

## 8. How to find file by contents

To do this you have to search for files using find and then add an `-exec grep` on. You can see an example of it below. `-l` tells it to only return the location.

<img width="488" height="175" alt="image" src="https://github.com/user-attachments/assets/7fc79c04-4b24-4dde-a37b-e1e2d8fe1cf8" />
