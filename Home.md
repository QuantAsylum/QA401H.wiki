_NOTE: There are several blog posts about the QA401H. Those will be left on the blog for historical reasons, but the example will be updated and moved to the Github Wiki (what you are reading now). The benefit of the wiki is that as you learn setup tricks for a different flavor of OS, they can be readily shared by users._

The QA401H is the headless version of software for the QA401 Audio Analyzer. There are three entities to consider:

* QA401 Hardware. This is the audio analyzer hardware. 
* QAAnalyzer. This is the GUI application that relies on the QA401 hardware. It runs on Windows 10 only.
* QA401H. This is the non-GUI application that relies on the QA401 hardware. It runs on Windows, Linux, Mac. 
* Tractor. This is a GUI application that drives the QAAnalyzer in a manufacturing or development setting. It handles repetitive tasks including logging measurements of different units. It can be programmed so that a lightly skilled operator can perform repetitive tests over and over very quickly with minimal interaction.

The expected workflow of the above tools is that you would use the QAAnalyzer application with its GUI to explore the operating limits of your hardware. The QAAnalyzer application provides a large set of tests allowing you to characterize the THD(N), frequency response, gains, etc. You can build an array of graphs based on statistical performance. In the end, it is a very powerful environment for designing and characterizing your hardware.

Once you have completed the design and characterization of your hardware, the QA401 hardware can then move to the manufacturing phase. In the manufacturing phase, you are interested in ensuring every unit of hardware you build is working as designed. This allows to ship hardware to a customer that works as expected. Mostly, you are looking for manufacturing faults: parts that weren't placed correctly (or missed entirely), faulty connectors, incorrect assembly of wiring, etc. It is the engineer's job to come up with an array of tests that can check for what the engineer believes might be the most common manufacturing failures based on their design. 

During manufacturing, you could use Tractor to drive the QAAnalyzer application. Tractor would then let you build test sequences. 

Alternately, you could use your own application to drive the QA401 hardware via the QA401H application. This requires more expertise to get working initially as you must write the code to control the QA401 hardware, but it gives you the ultimate in flexibility.

The QA401H application runs a small web server that lives in a command line interface. That webserver can then receive commands from your application. The webserver speaks REST, which means any software language that can interact with a web server can easily control the QA401H hardware. As an example, the blog post [HERE](https://quantasylum.com/blogs/news/qa401h-rest-and-python?_pos=1&_sid=403d0bc6c&_ss=r) shows how to make a THD measurement using Python. 

## Running QA401H on Windows

1. Install the QAAnalyzer.exe application and ensure you can use the QA401 hardware. Close the QAAnalyzer application.
2. Download the latest release of the QA401H application from [HERE](https://github.com/QuantAsylum/QA401H/releases).
3. Unzip the zip file into the directory of your choice
4. Open a command window in that directory and navigate into the 'publish' folder
5. With the QA401 hardware connected to your machine, type ```dotnet qa401h.dll```

Your window should appear as follows:

![image](https://user-images.githubusercontent.com/27789827/98142176-51146080-1e7c-11eb-978a-410e1578779b.png)

Note that the output says to go the following URL: ```http://localhost:9401``` This will open the REST interface for the QA401H and will also confirm that the webserver is working correctly:

![image](https://user-images.githubusercontent.com/27789827/98142627-e1eb3c00-1e7c-11eb-8a43-14447361b028.png)

## Running QA401H on Linux/Mac

Depending on the precise OS you are running, the steps below might need to be modified, but will hopefully be close. Thanks to the various users that have blazed the trail here with instructions and tweaks on the forum and in mails. If you learn of a trick for another distro, please feel free to post it on the [FORUM](https://forum.quantasylum.com/) and it can be linked back or you can ask for Wiki access and make a page.

### Step 1
Install the DotNet Core runtime. This comes from Microsoft and is located [HERE](https://docs.microsoft.com/en-us/dotnet/core/install/linux).

### Step 2
Install LibUSB. This may already be present on your distro. But if not, you can use the command below. If it is already present, running it again doesn't hurt anything. 

```sudo apt-get install libusb-1.0-0```

QA401H relies on ```System.Drawing```, which requires native libraries that may not be present on your Linux install. Those can be installed with:
```
sudo apt install libc6-dev 
sudo apt install libgdiplus
```

### Step 3
Make the hardware device known to the OS. The sequence below is  

sudo sh -c 'echo "SUBSYSTEM==\"usb\", ATTRS{idVendor}==\"16c0\", ATTRS{idProduct}==\"4e27\", MODE==\"0666\"" > /etc/udev/rules.d/51-qa401.rules'

cat /etc/udev/rules.d/51-qa401.rules

sudo udevadm control --reload-rules