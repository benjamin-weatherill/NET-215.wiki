Linux Password Recovery
1. Start Linux VM, when it first starts booting hit the letter 'e' to edit the startup file
2. Find the line that starts with linux. Cursor to the end of the line and delete the end of the line that says "ro quiet splash" and replace it with rw init=/bin/bash
3. Hit ctrl-x or F10 to boot from this new startup file.
4. When the startup text stops scrolling hit return 
5. Type passwd root and then return. You will need to type the new password in twice. NOTHING WILL SHOW UP ON THE SCREEN AS YOU TYPE THE PASSWORD.
6. You can also change the password for other users. (type ls /home to see the other users)
