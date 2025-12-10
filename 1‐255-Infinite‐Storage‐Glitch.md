[Welcome to the Infinite-Storage-Glitch wiki!
](https://github.com/barionleg/2D-Barcode/wiki/1%E2%80%90255-Infinite%E2%80%90Storage%E2%80%90Glitch/)


Why we hunting on things between 1-255? Are you a woman? I have good theory about how to take with all this information to other planets?
genetic info exchange between different planets are a long experience!
gärna testa om du är intresserad! Y.K.W.I.M.?
Because we are a satelites or I like to say on wordiginal Physi©hemie: ©₽¥₮Hიk & ₡₽¥₮Hი©A [All that symbols showing Å_$₽€₡₮I℞µ₼]

f.r.i.ჼ჻e.n.d.s.

# Infinite-Storage-Glitch

![ezgif com-gif-maker](https://user-images.githubusercontent.com/96934612/219563410-7728447d-5482-41ae-a3ff-cf8446e16ab7.gif)

Explanation 4 nerds
-------------
The principle behind this is pretty simple. All files are made of bytes and bytes can be interpreted as numbers ranging from 1-255. This number can be represented with pixels using one of two modes: RGB or binary.

**RGB**:
The cooler mode. Every byte perfectly fits inside one of the colors of an rgb pixel. One rgb pixel can contain 3 bytes at a time. You just keep adding pixels like this until you run out of data. It is leagues more efficient and quick than binary.

**Binary**:
Born from YouTube compression being absolutely brutal. RGB mode is very sensitive to compression as a change in even one point of one of the colors of one of the pixels dooms the file to corruption. Black and white pixels are a lot harder to mess up. Every pixel is either bright representing a 1 or dark representing a 0. We string these bits together to get bytes and continue until we run out of data. 

Both of these modes can be corrupted by compression, so we need to increase the size of the pixels to make it less compressable. 2x2 blocks of pixels seem to be good enough in binary mode.

To make it easier on the user, we also include all the relevant settings used to create the video on the first frame of the video. This allows the program to know what mode the video is in and what size to use in order to avoid making the user remember.