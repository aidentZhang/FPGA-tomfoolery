# FPGA-tomfoolery

This is going to be a record of learning verilog on the PYNQ Z2 board. There exists a lot of documentation for it, but very little for my very specific setup (PYNQ Z2 with a macbook, running Vivado on parallels).

This journey has only started, but I've alredy spent way too long troubleshooting some extremely annoying issues. For reference, I am following Umer Farooq's getting started tutorial: https://blog.umer-farooq.com/a-pynq-z2-guide-for-absolute-dummies-part-i-fun-with-leds-and-switches-47dd76abf9a9 

His guide is excellent but doesnt address a couple of very mac-specific questions, which makes sense because who in their right mind would use a mac for Vivado. 

My setup is as follows: 
MBP 14 inch, M4 Pro highest spec, 24gbs of RAM
Parallels student license running windows, allocated 16gbs of RAM
PYNQ Z2 FPGA dev board

Issues I found:
# Vivado does not have the board when setting up a Vivado project or the board dissapears after downloading it (Tutorial Part II)
During project setup, there exists a "Xilinx Board Repo" from which users can download board files from. Once I clicked download, the board dissapeared in the menu despite being downloaded. Loading board files into the file path does nothing either

Solution: When installing MAKE SURE TO CHECK ZYNQ-7000 IN THE INSTALL BOARDS SECTION. The PYNQ Z2 is a ZYNQ 7000 board, and if you don't check that off, Vivado can't create a board project with those settings for whatever reason.

# Vivado Hardware Manager does not detect the board (Tutorial Part II)
In part II of Farooq's tutorial, uploading the files to the FPGA requires the hardware manager to recognize the PYNQ Z2 board. This would never work for me. I tried installing cable drivers, but due to some incompatability with ARM on Windows, the install failed every time. Even if the install went through it is unknown whether it would of fixed this.

Solution: Use openFPGAloader. Run "brew install openFPGAloader". 
Then run "openFPGAloader --detect".
This should appear: 
>
>No cable or board specified: using direct ft2232 interface
>
>Jtag frequency : requested 6.00MHz    -> real 6.00MHz
>
>index 0:
>
>  idcode   0x something
>
>  type     ARM cortex A9
>
>  irlength 4
>
>index 1:
>
>  idcode 0x something
>
>  manufacturer xilinx
>
>  family zynq
>
>  model  xc7z020
>
>  irlength 6

Locate the .bit file located in your Vivado project under the folder "impl_1". Find the path to the .bit file. I had to copy it into my macbook's documents folder.

Navigate into the folder it is in through terminal.

run "openFPGAloader -m -b pynq_z2 FILE_NAME.bit"

This will load the .bit file onto the FPGA's RAM. 
