# Install on Linux Fedora 29
Okay I did have to install a few more packages/modules than mentioned in the Readme.md for manim.  Here is an excerpt of my history, which in the end gave a working demo just fine.  Hope this helps some folks:

From the 3blue1brown (Grant Sanderson) fellow on YouTube, animations are done using "manim" on his GitHub at https://github.com/3b1b/manim .
Did a git clone,<br>
**git clone https://github.com/3b1b/manim<br>**
and followed the Readme.md.  Found I needed to install a lot of Python packages on my Fedora 29 machine, with both "dnf install" (my preferred) and with "pip2" and "pip3" (I try to keep both versions with same modules).  A summary of what I had to do is<br>

**sudo dnf install cairo python2-cairo python3-cairo<br>**
**sudo dnf install ffmpeg<br>**
**sudo dnf install sox sox-devel sox-plugins-nonfree<br>**
**sudo dnf install python2-tqdm python3-tqdm<br>**
**sudo dnf install python2-colour-runner python3-colour-runner<br>**
**sudo dnf install opencv-doc opencv opencv-devl python2-opencv python3-opencv<br>**
**sudo dnf install opencv-doc opencv opencv-devel python2-opencv python3-opencv<br>**

and the pip's<br>

**sudo pip3 install colour<br>**
**sudo pip install colour<br>**
**sudo pip3 install cv2-wrapper<br>**
**sudo pip2 install cv2-wrapper<br>**

Then I could run the Readme example of a square morphing into a circle:<br>
python3 extract_scene.py example_scenes.py SquareToCircle -pl    (<<< that is pee-ell, by-the-way:)<br>
from the manim directory.

It put the generated mp4 file in<br>
dhcp-129-59-117-197/gabe :<Code/manim 206 >ls media/videos/example_scenes/480p15
./  ../  SquareToCircle.mp4

