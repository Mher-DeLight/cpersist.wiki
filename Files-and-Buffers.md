> [!WARNING]
> This page is still Work-in-Progress.

One of the most essential concepts in a data persistence library is data files. Files are how data propagates across sessions: when the program first runs, the wanted data is written to a file, which continues to exist even after the program closes. Then, when the program is then opened again, it may read from that file to restore its data.
However, directly writing to a file on every `write()` will quickly prove to be inefficient, because writing data to a disk is far slower than, say, directly writing it to memory. So many persistence libraries, including _cpersist_ use __write buffers__. A write buffer is a section in memory data is written to _before_ it is written to the disk. Let us demonstrate.

```cpp
#include <cpersist/cpersist.h>

int main() {
    SaveManager saveMgr;
    saveMgr.enable_encryption(false);

    saveMgr.open("myfile");
    saveMgr.write("number", 3);
    saveMgr.commit();
}
```
Let us break down this snippet. `SaveManager saveMgr;` here constructs a `SaveManager` object.
> [!NOTE]
> Although allowed, we recommend you don't construct multiple `SaveManager` object with overlapping lifetimes, because it might cause weirdness with file writing and loading.

`saveMgr.enable_encryption(false);` this line disables encryption. We will discuss encryption later.

After that, we call `saveMgr.open("myfile");`. Because of the reasons we discussed earlier, `open()` here does __not__ immediately create a file. Instead, it creates a _buffer_ that will later be written into a file. We call it "myfile" and not, say, "mybuffer" because, although it is indeed a buffer, it's often easier to think of it as a file.

`saveMgr.write("number", 3);` writes the number `3` under the key "number." We will discuss `write()` functions in a later page.
`saveMgr.commit();` is the important part. This line takes the _last opened buffer_, in this case "myfile", and dumps the buffer into a file with the same name. After this function is called, a file with the name `myfile.bin` has been created and written the number `3` to. If you try opening the file, however, you will not see the number 3 directly. This is because of the way information is _serialized_. We will discuss serialization in a future chapter.