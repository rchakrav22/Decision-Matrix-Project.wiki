I started my search for software and came across a program that seemed to do exactly what I was looking for. The program was written by PopularDemand [1]. I liken this to using a function or features from other programs that may be install in packaged software like RapidMiner.

Upon implementing the code into Jupyter Notebook it immediately displayed errors. Upon further investigation the issues was identified as version differences of Python code [2].  The way the Python now read and understood the script had changed. The code was reviewed and adjusted so Python 3.5.1 could execute the program correctly. 

The program creates "dictionaries" [5] from given inputs provided by the user and performs computations on those dictionaries to arrive at the computed decision matrix result.

https://cloud.githubusercontent.com/assets/19666710/15681722/620bd530-2728-11e6-836e-7a7c3d95ec07.png

After getting the decision matrix program to run I attempted to create a static Graphic User Interface (GUI)[7]. This step required many attempts to download files that could support the creation of a GUI. I selected QT console to help create the GUI as it had a very simple click-and-drag interface to create a GUI. 

https://github.com/rchakrav22/Decision-Matrix-Project/issues/1

Unfortunately I ran into more coding issues and was unable to finish the implementation of this static GUI
    