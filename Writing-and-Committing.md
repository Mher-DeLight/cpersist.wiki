> [!WARNING]
> This page is Work-in-Progress.

The most essential actions in a data persistence library are writing and reading. While reading will be covered in a later section, we will explain how writing and committing works in this page.

In cpersist, what writing does is _serialize data and load the result into the file buffer_. In simple words, it turns the data into zeros and ones ("serialization") and puts those zeros and ones into the buffer. However, we realize that, at some point, you would want to _read_ the data. This causes a problem. Let us demonstrate.

***

Assume we have a file `myfile.bin`. Let us write & commit, say, the player's score, 3, to it. The binary representation of 3 is "00000011". The file becomes:
```
00000011
```
Now let us write & commit, say, the player's health, 8, to the file. The binary representation of 8 is "00001000". We append it to the end of the file so that our 3 doesn't disappear. Our file becomes:
```
00000011 00001000
```
Now we close the program and reopen it. Right now, _all_ the information we have is the file above. Now what if we want to load the player's score? How do we know which one it is? Is is 3, 00000011, or 8, 00001000? With our current information, there's no way to know.

That's why we have _keys_ associated with our values. A _key_ is a piece of information that matches with its data, making the act of finding the value simply finding the key and getting its associated value. Let us demonstrate.

Let us write the player's score, 3, again, but this time under the key "a". The binary representation of "a" is 01100001. Usually, we would write the data contiguously, but for simplicity, we'll add an arrow that points from the key to the value. Our file becomes:
```
01100001 → 00000011
```
Let us write the player's health, 8, under the key "b", whose binary representation is 01100010. Our file becomes:
```
01100001 → 00000011
01100010 → 00001000
```
Now if we want to find the player's health, we simply get the data associated with its key, which is "b". Here, we find that this value is 00001000, which is indeed the player's health we just saved.


***

Now that we have understood the importance of having keys, we can see how we use `write()` in cpersist. To use write, you simply do:
```cpp
SaveManager saveMgr;
saveMgr.open("myfile");
saveMgr.write("mynumber", 3); // the writing is done here
```
What this does is that it writes the number `3` and associates the key `mynumber` with it.

== continue writing later ==