# What is a UMSBT file
Animal Crossing: New Leaf handles text using a `.umsbt` file. The `umsbt` file type is best described as an archive of other files (like a `zip` file) usually containing `msbt` files. In the European version, there are 5 `msbt` files in a `umsbt` archive. To put it simply, `umsbt` is a `.zip` archive, and `msbt` is a `.txt` file.

## Okay, but what are the differences between ZIP and UMSBT?
UMSBT is a proprietary format, meaning it requires propriety software to open. Nintendo owns the original program that can open these types of files, though we have tools that can do a similar function to what Nintendo's proprietary development software could do in regards of `umsbt` files. Meanwhile, ZIP is an open standard that can be read by most computers.

# The fun part: Editing
Now that we got the boring yada yada blah blah blah out of the way, it's time to get this editing show on the road!

Since this page is gonna cover a lot (and I mean, a **lot**), I'm gonna have to split it up into multiple sections. Navigating shouldn't be too hard, as not only will you be able to use the sidebar on the.. side, you'll also have hyperlinks here to get to where you wanna go. Though, keep in mind some sections may not be as up to date as others, and this page is still a work in progress. If something isn't hyperlinked, it probably doesn't exist. Everything is also subject to change.
## Index
* [Getting Started](https://github.com/vilijur/acnl-translated/wiki/Editing-(U)MSBT-files#getting-started)
* [Extracting the File](https://github.com/vilijur/acnl-translated/wiki/Editing-(U)MSBT-files#extracting-the-file)
* [Editing the File](https://github.com/vilijur/acnl-translated/wiki/Editing-(U)MSBT-files#editing-the-file)
* [Hex Editing](https://github.com/vilijur/acnl-translated/wiki/Editing-(U)MSBT-files#hex-editing)
* [Saving the File](https://github.com/vilijur/acnl-translated/wiki/Editing-(U)MSBT-files#saving-the-file)
* [Repacking](https://github.com/vilijur/acnl-translated/wiki/Editing-(U)MSBT-files#repacking)
* [Play Testing](https://github.com/vilijur/acnl-translated/wiki/Editing-(U)MSBT-files#play-testing)

# Getting Started
To get started, we're gonna need a few things. One of those is [MSBT Editor Reloaded](https://github.com/IcySon55/3DLandMSBTeditor/releases/). Although quite old, it should run perfectly fine on Windows 10. You'll also need a Windows install, minimum being Windows 7 (If you do decide to use Windows 7, make sure to run it in a Virtual Machine with no internet access). You'll also need either [7-Zip](https://www.7-zip.org/) or [WinRAR](https://www.win-rar.com/start.html?&L=0) to extract the `rar` file. To "install" MSBT Editor Reloaded, extract the contents to a folder. You can then make a shortcut to it on your Desktop. Open it up and make sure it loads. That's it, you're ready to get editing.

# Extracting the File
Now, depending on how you extracted the ROM, you may have an `UMSBT` file or `MSBT` file. If you have an `MSBT` file, then skip this part, but if you have a `UMSBT` file, you'll need to extract it first. You can't extract it with File Explorer, so you'll need to use MSBT Editor Reloaded. Open it if you haven't already, then go to the toolbar at the top. Hover over to Tools, then UMSBT, then Extract. (You can also press F9)
![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Extracting%20a%20File/Extracting.png?raw=true)

You'll then be given a window that looks like this:

![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Extracting%20a%20File/Extracting2.png?raw=true)

This is where you locate and choose the file (in this case, `SYS_2D_UI.umsbt`). After you select the file, you'll be presented with this window... 

![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Extracting%20a%20File/Extracting3.png?raw=true)

...where you should select the folder where you want to extract the contents of the `umsbt` file. If you get this message, you're good to go!

![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Extracting%20a%20File/Extracting4.png?raw=true)

# Editing the File
Now comes the exciting bit, the actual editing. If you try and open the `msbt` file like you would a normal file type, Windows will ask what program to use. Locate `MsbtEditor.exe` and select it. From now on, Windows should open `MsbtEditor.exe` when you attempt to open a `msbt` file. Makes things a little bit easy if I do say so myself.

Here's what the editor looks like with a file open:
![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Editing%20a%20File/Editing1.png?raw=true)

On the left are the strings:

![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Editing%20a%20File/Editing2.png?raw=true)

As you can see, it shows I'm on string 010. If you don't know what strings are, they're basically segments of the file that contains something that isn't just `00 00 00 00 00 00`, a section if you will. You can also add, save and delete strings with the respective buttons (represented by icons), though it might be best left untouched.

On the right there are three boxes, Edit, Original, and Hex View. This is what the Edit and Original boxes look like:

![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Editing%20a%20File/Editing3.png?raw=true)

The box on the left is where you put all your super swag epic edits in, while the box on the right is what the original text said. This will be overwritten when saving. Other then that, not much else to it.

Here is the Hex View:

![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Editing%20a%20File/Editing4.png?raw=true)

It is exactly what it says it is: a hex view. You can see, and modify, the hex values using this. This comes in handy later. We'll talk more about it in [Hex Editing](https://github.com/vilijur/acnl-translated/wiki/Editing-(U)MSBT-files#hex-editing)

Finally, the bar at the bottom:

![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Editing%20a%20File/Editing5.png?raw=true)

This is basically a status bar, and nothing more. It tells you what string you're on, the status of the file, and how many strings there are in the file.

# Hex Editing
This is currently a work in progress, and will be made available at a later date. In fact, it might be so big that I give it a separate page. Whatever the case might be, I will cover the basics here.

# Saving the File
So, you've gone though the strings and made some edits. Excellent! Now, let's save that hard work. In fact, it's really simple! So simple that I don't even need to provide images. Just save the file like you'd save any ol' file. File, Save, and you're done!

# Repacking
Now that you've saved your `msbt` file, it's time to pack it up into a `umsbt` file again.

Go to Tools, UMSBT, Pack (you can also press F9)

![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Repacking/Repacking.png?raw=true)

You'll be given this window:

![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Repacking/Repacking2.png?raw=true)

Choose where you extracted your files to, then press OK. Then, enter the name of the UMSBT you edited, then press save.

![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Repacking/Repacking3.png?raw=true)

If it works, you'll receive this message:

![](https://github.com/vilijur/wikiimages/blob/main/Wiki%20images/CTA:ANS:BA/Repacking/Repacking4.png?raw=true)

Give yourself a pat on the back, and maybe go and get some tea, hmm?

# Play Testing
Now, time to make sure your file actually works. This is where a hacked 3DS comes into play. First, create a new directory called `luma`, then create a folder and call it `titles`. Inside the titles folder, put the TitleID for your copy of AC:NL. You can find it using FBI. Inside the Title ID folder, make another folder called `romfs`(make sure it's all lowercase), then make a folder called `Script` (make sure the S is capitalised). Next, make a folder with the same name as where the UMSBT file was stored (For example, `SYS_2D_UI.umsbt` was stored in the `Str` folder, so I would make a folder called Str), then copy the modified file that you made into that folder. (If it's MailN or MailR, make sure to make the sub folder where the umsbt was stored). Take out your 3DS's SD Card and copy the `luma` folder and put it on the **root** of your 3DS's SD Card. If it asks to replace anything, allow it to. Put the SD Card into your 3DS and turn it on while holding SELECT. Make sure `Enable game patching` is enabled, then press start to save. Open up Animal Crossing: New Leaf and see if it took effect. Depending on the file modified, it may take a while, so I recommend using a plugin like [Vapecord](https://github.com/RedShyGuy/Vapecord-ACNL-Plugin) to help get into the situation needed to trigger the modified text. Once you've confirmed it has been modified, give yourself another pat on the back, because you've just completed the most tedious part. Take a break, you deserve it.