So you want to add new music into the engine, then follow these steps.

**1.-** Head to **Included Files** and you will see the following files inside it.

![Example](https://imgur.com/rZ2ns2u.png)

Once inside that folder, import a music file such as a .mp3 or a .ogg file (I recommend the latter one) and remember the name you gave to it.

**2.-** Once you add the file, open **gmemusicini.ini** and add the following information in there.

![Example](https://imgur.com/D6J2nKy.png)

**3.-** Save the changes and find a script called **init_globals_music()**, once you open the script create a variable with this format.

![Example](https://imgur.com/iKkNMGe.png)

**4.-** If you did the previous steps correctly, open any level and right-click the controller object which is usually found at the top-left corner of the room and you will see the following menu.

![Example](https://imgur.com/TI9UmMM.png)

Open **Creation Code** and replace the value on _levelmusic_ with the variable you just created.
![Example](https://imgur.com/uhFIuck.png)

Then give the engine a go and if it works correctly you should be able to listen to the music you just added, otherwise the game will splat a error right on your face and you'll have to find what's wrong.