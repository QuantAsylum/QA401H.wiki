_NOTE: There are several blog posts on using the QA401H (linked at the bottom of this page). Those will be left on the blog for posterity, but the examples will be updated and moved to the Github Wiki (what you are reading now). The benefit of the wiki is that as setup tricks for a different OS flavors are learned, they can be readily shared by users._

## Background
The QA401H is the headless version of software for the QA401 Audio Analyzer. There are four entities to consider:

* QA401 Hardware. This is the audio analyzer hardware. 
* QAAnalyzer. This is the GUI application that relies on the QA401 hardware. It runs on Windows 10 only.
* Tractor. This is a GUI application that drives the QAAnalyzer in a manufacturing or development setting. It handles repetitive tasks including logging measurements made across many units. It can be programmed so that a lightly-skilled operator can perform repetitive tests over and over very quickly with minimal interaction.
* QA401H. This is the non-GUI application that relies on the QA401 hardware. It runs on Windows, Linux, Mac. 

The expected workflow of the above tools is that you would use the QAAnalyzer application with its GUI to explore the operating limits of your hardware. The QAAnalyzer application provides a large set of tests allowing you to characterize the THD(N), frequency response, gains, etc, and you can build series of graphs outlining the statistical performance of your product. In the end, it is a very powerful environment for designing and characterizing your hardware.

Once you have completed the design and characterization of your hardware, the QA401 hardware can then move to the manufacturing phase. In the manufacturing phase, you are interested in ensuring every unit of hardware you build is working as designed. This allows to ship hardware to a customer that works as expected. Mostly, you are looking for manufacturing faults: parts that weren't placed correctly (or missed entirely), faulty connectors, incorrect assembly of wiring, etc. It is the engineer's job to come up with an array of tests that can check for what the engineer believes might be the most common manufacturing failures based on their design. 

During manufacturing test, you could use Tractor to drive the QAAnalyzer application. Tractor would then let you build test sequences. 

Alternately, you could use your own application to drive the QA401 hardware via the QA401H application. This requires more expertise to get working initially as you must write the code to control the QA401 hardware, but it gives you the ultimate in flexibility.

The QA401H application runs a small web server that lives in a command line interface. That webserver can then receive commands from your application. The webserver speaks REST, which means any software language that can interact with a web server can easily control the QA401H hardware. As an example, the blog post [HERE](https://quantasylum.com/blogs/news/qa401h-rest-and-python?_pos=1&_sid=403d0bc6c&_ss=r) shows how to make a THD measurement using Python. 

## Links to Topics below
[Running on Windows](#Running-QA401H-on-Windows)

[Running on Linux/Mac](#Running-QA401H-on-LinuxMac)

[Tweaks for Mac](#Tweaks-for-MacOS)

## Running QA401H on Windows

1. Install the QAAnalyzer.exe application and ensure you can use the QA401 hardware. Close the QAAnalyzer application.
2. Download the latest release of the QA401H application from [HERE](https://github.com/QuantAsylum/QA401H/releases).
3. Unzip the zip file into the directory of your choice
4. Open a command window in that directory and navigate into the 'publish' folder
5. With the QA401 hardware connected to your machine, type ```dotnet qa401h.dll```

Your window should appear as follows:

![image](https://user-images.githubusercontent.com/27789827/98142176-51146080-1e7c-11eb-978a-410e1578779b.png)

Note that the output shows the following URL: ```http://localhost:9401``` This will open the REST interface for the QA401H and will also confirm that the webserver is working correctly:

![image](https://user-images.githubusercontent.com/27789827/98142627-e1eb3c00-1e7c-11eb-8a43-14447361b028.png)

## Running QA401H on Linux/Mac

Depending on the precise OS you are running, the steps below might need to be modified, but will hopefully be close. Thanks to the various users that have blazed the trail here with instructions and tweaks on the forum and in mails. If you learn of a trick for another distro, please feel free to post it on the [FORUM](https://forum.quantasylum.com/) and it can be linked back or you can ask for Wiki access and make a page.

### Step 1
Install the DotNet Core runtime. This comes from Microsoft and is located [HERE](https://docs.microsoft.com/en-us/dotnet/core/install/linux).

### Step 2
Install LibUSB. This may already be present on your distro. But if not, you can use the command below. If it is already present, running it again doesn't hurt anything. 

```sudo apt-get install libusb-1.0-0```

You will need to make a link to the actual library. This is covered in more detail [here](https://github.com/LibUsbDotNet/LibUsbDotNet/pull/31/commits/84cee03bcab0547b0e73187a2de04c1468a4a92e). 
If you are seeing an error that the libusb cannot be loaded, it's due to the fact outlined in the link above

```cd /lib/x86_64-linux-gnu
sudo ln -s libusb-1.0.so.0 libusb-1.0.so```

QA401H relies on ```System.Drawing```, which requires native libraries that may not be present on your Linux install. Those can be installed with:
```
sudo apt install libc6-dev 
sudo apt install libgdiplus
```

### Step 3
Make the hardware device known to the OS. The original sequence in the blog [here](https://quantasylum.com/blogs/news/qa401-headless-linux?_pos=2&_sid=403d0bc6c&_ss=r) has been updated by user Blurpy (with some really good background) in the [forum](https://forum.quantasylum.com/t/qa401-on-linux-desktop/171/7).   

```
sudo sh -c 'echo "SUBSYSTEM==\"usb\", ATTRS{idVendor}==\"16c0\", ATTRS{idProduct}==\"4e27\", MODE=\"0666\"" > /etc/udev/rules.d/51-qa401.rules'

cat /etc/udev/rules.d/51-qa401.rules

sudo udevadm control --reload-rules
```

### Step 4
Plug-in or re-plug the QA401. The QA401H application requires the hardware to be plugged in BEFORE starting the QA401H application. If you forget to plug-in the QA401 and then start the QA401H application, you must close the app, plug-in the hardware and re-start the application.

Note that if the QA401H device has already been configured (that is, had its FGPA programmed), then the QA401H application will be ready. If the QA401 hardware has not been configured, it will be configured.

### Step 5
Verify the QA401 is shown in the list of connected devices using the 'lsusb' command. 
![image](https://user-images.githubusercontent.com/27789827/98148035-a99a2c80-1e81-11eb-96c8-bd68b8ea8d08.png)

### Step 6
Download the QA401H zip from Github. It is located [HERE](https://github.com/QuantAsylum/QA401H/releases). Unzip it into the directory of your choice.

### Step 7
Open a terminal in the directory that hosts the application unzipped above, navigate into the 'publish' folder and type

```dotnet qa401h.dll```

This will launch the QA401H application. The QA401H application will configure the FPGA if needed.

The QA401H application then should enter it's idle state. You should also see the LINK and ATTEN LEDs active.

![image](https://user-images.githubusercontent.com/27789827/98149124-fd0c7a80-1e81-11eb-8f49-cae0bd96b1f5.png)

### Step 8

Note in the screen shown in Step 7 you can see a URL: http://localhost:9401. Use your browser to navigate to that link. You should see the REST interface displayed in the browser:

![image](https://user-images.githubusercontent.com/27789827/98149596-4361d980-1e82-11eb-9541-aca97657bf44.png)

### Step 9
With the QA401H app up and running, we can now get ready to make a simple THD measurement. Put the QA401 hardware into loopback mode by connecting the output to the input. That is, connect the L+ OUTPUT to the L+ INPUT. And short the L- INPUT with a shorting block. 

### Step 10

For the commands below, you can build them into your measurement app or for prototyping you can use an application such as cURL to issue a series of HTTP commands from another terminal window. The -d "" in cURL specifies a body and sets the body length to be zero. The -X lets us specify the HTTP verb and the URI/URL. 

The first command we send will disable the QA401 attenuator. We do this by stating we want the max input level to be +6 dBV. The other legal value is +26 dBV (which engages the attenuator).

```curl -d "" -X PUT http://localhost:9401/Settings/Input/Max/6```

After issuing this command, you should hear a relay click inside the QA401, and the front-panel ATTEN LED should extinguish.

Below, you can see the cURL command issued in a terminal on the right. This is a simple HTTP PUT. On the left, you can see the QA401H application processing the command.

![image](https://user-images.githubusercontent.com/27789827/98149785-8623b180-1e82-11eb-8ca4-6050ff7b29d7.png)

Next, let's set the FFT size to 32768

```curl -d "" -X PUT http://localhost:9401/Settings/BufferSize/32768```

Next, let's enable Audio Generator #1, set the frequency to 1000 Hz and set the amplitude to -1 dBV

```curl -d "" -X PUT http://localhost:9401/Settings/AudioGen/Gen1/On/1000/-1```

The above statements set up the QA401 hardware. We could also have specified filter types, sample frequency and other parameters.

Now that we have the hardware setup as we want, we can kick off an acquisition using

```curl -d "" -X POST http://localhost:9401/Acquisition```

The command above will return after the acquisition is done, which should take about 1 second given the settings we applied. And once the POST has returned, we can ask the QA401 to compute the THD of the acquisition, out to 20 KHz and assuming a 1 KHz fundamental.

```curl -d "" -X GET http://localhost:9401/ThdDb/1000/20000```

At this point, take a look at the QA401H response to the POST command issued above and highlighted below. You can see the elapsed time was 0.95 seconds, during this time the frame of audio was emitted and captured. For those not familiar with the QA401 hardware, it generally operates on packets or bursts of audio. The manual included with the QA401 install for Windows has a good explanation of the process. 

![image](https://user-images.githubusercontent.com/27789827/98149840-976cbe00-1e82-11eb-9736-5eb9ae82acdc.png)

The next two commands are the same command: A THD computation performed on the acquired data and shown in the picture below. The first instance took about 20 mS, but the subsequent call took about 680 microseconds. This is the JIT (just-in-time) aspects of the JIT compiler at work. The first time code runs it runs slowly as the compiler optimizes the IL bytecode down to machine instructions. But after the first run, it's very fast. 

The second point to make here is that large data sets aren't being pulled across for each calculation. The data you've acquired remains in the QA401H application (unless you request to pull it across). So basic calculations such as THD, RMS, amplitudes at various frequencies will be exceedingly fast to make. The QA401 REST API outlined in the localhost:9401 web page goes into the return types in much more detail. 

![image](https://user-images.githubusercontent.com/27789827/98149877-a5224380-1e82-11eb-8da9-13a6276962cf.png)

Finally, let's switch back to the browser and request a plot of the frequency domain data we've acquired for the left channel. This is done via an HTTP GET.

http://localhost:9401/Graph/Frequency/In/0

![image](https://user-images.githubusercontent.com/27789827/98149941-bb300400-1e82-11eb-9739-398bdf4c2a5c.png)

The ability to generate graphs won't be a primary use case of the QA401H application. Instead, it's provided primarily as a way for developers to sanity check what they are seeing during development. 

## Tweaks for MacOS

The following was submitted by user PC, who notes the following deviations from the blog post were required:

- Instead of installing libusb with apt-get, install it with ```brew install libusb```
- by running ```ls -l /usr/local/lib | grep libusb``` you should see symlinks to ```../Cellar/libusb```
- running ```dotnet QA401.h``` now will likely fail due to not being able to find the lib:

Exception in Usb.Open: libusb-1.0 library not found.  This is often an indication that libusb-1.0 was installed to '/usr/local/lib' and mono.net is not looking for it there. To resolve this, add the path ```'/usr/local/lib'``` to ```'/etc/ld.so.conf'``` and run ```'ldconfig'``` as root. (http://www.mono-project.com/DllNotFoundException)

to solve this, you can set the env variable ```LD_LIBRARY_PATH``` to point at ```/usr/local/lib```:

```export LD_LIBRARY_PATH=/usr/local/lib/ && dotnet QA401H.dll```

Now the http server should start and connect to the QA401.


## Other Resources

If you want to share some tricks you've discovered for getting the QA401H app to run on your particular OS or application, please feel free to:
1. Post on the forum and we'll link it back to the wiki
2. Post in the Github Issues on the QA401 and we'll link it back to the wiki
3. If you have a lot of content and would like a Wiki page, just ask!

### Blog
_Note the blog links might have API examples that are out of date. Please refer to this Wiki for the latest information._
[QA401 Headless & Linux Support](https://quantasylum.com/blogs/news/qa401-headless-linux?_pos=2&_sid=403d0bc6c&_ss=r)
[QA401H, REST and Python](https://quantasylum.com/blogs/news/qa401h-rest-and-python?_pos=1&_sid=5fcb836b3&_ss=r)

### Forum
Forum Post by Blurpy:
[QA401 on Linux Desktop](https://forum.quantasylum.com/t/qa401-on-linux-desktop/171)

### Other
Audio Analyzer in a webpage using REST by Blurpy [here](https://github.com/blurpy/qa401w). This is really good (and performant) example of what can be achieved via REST for driving test and measurement. Blurpy has has driven some very good change requests (eg CORS headers) to make the tiny server friendly to browsers. 



