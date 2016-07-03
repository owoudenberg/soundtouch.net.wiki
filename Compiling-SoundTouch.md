Before compiling, notice that you can choose the sample data format if it's desirable to use floating point sample data instead of 16bit integers. See section "sample data format" for more information.
For the C# port both sample data formats are build-in, you only have to specify the correct generic type on the SoundTouch class. SoundTouch&lt;**short**&gt; for 16bit integers, or SoundTouch&lt;**float**&gt; for floating point.

###Building in Microsoft Windows
Project files for C# are supplied with the source code package. Go to the Microsoft website and download [Visual Studio](https://www.visualstudio.com/en-us/products/visual-studio-express-vs.aspx).
The final executable will appear under the "SoundTouch\bin\Release" directory. 

###Building with Mono
The SoundTouch library compiles with mono. SoundTouch requires mono version 3.0 or later. When you have mono 4.0 installed, you have build the libraries for the v4.5 framework.

To build and install the binaries, run the following commands in the /soundtouch.net directory

```xbuild SoundTouch.Net.sln```

with mono version 4.0 and later:

```xbuild SoundTouch.Net.sln /p:TargetFrameworkVersion="v4.5"```