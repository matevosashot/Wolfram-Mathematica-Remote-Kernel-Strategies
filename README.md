# Wolfram Mathematica Remote Kernel Strategies

Original source code in original/ directory is taken from [here](https://library.wolfram.com/infocenter/Conferences/7250/) presented Sascha Kratky at the 2008 Wolfram Technology Conference.


Requirements
------------

* A Wolfram [*Mathematica*][wmma] product (*Mathematica*, gridMathematica, Wolfram Finance Platform).
* OpenSSH client and server under Linux and OS X.
* [PuTTY][putty] on a Windows *Mathematica* front end machine.
* An SSH server on a remote Windows *Mathematica* kernel machine. See the [Tunnel manual][manual]
  for a list of supported SSH servers.

Connection Guide
----------------
TESTED ON WOLFRAM MATHEMATICA 14.0 on MACOS.

1. Evaluation > Kernel Configuration Options... 
![Step 1: Kernel Configuration Options](images/img1.png)

2. Select "Basic Options", then "Remote machine". Write `127.0.0.1` for "Remote host" (this step is important).
![Step 2: Select On](images/img2.png)

3. Now select "Advanced Options" and fill the fields as follows:
![Step 3: Advanced Options](images/img3.png)

MLOpen Arguments: `-LinkMode Listen -LinkProtocol TCPIP -LinkOptions MLDontInteract -LinkHost 127.0.0.1`

Launch Command (example): ``"/Users/ashmat/Library/Mathematica/FrontEnd/tunnel.sh" compute2 " /usr/local/bin/wolfram" "`linkname`"``

here `compute2` can be a server configuration stored in `.ssh/config` file.

4. Select the remote kernel: Evaluation > Notebook's kernel > compute2
![Step 4: Select Remote Kernel](images/img4.png)




[manual]:https://github.com/sakra/Tunnel/blob/master/MANUAL.md
[putty]:http://www.chiark.greenend.org.uk/~sgtatham/putty
[wmma]:http://www.wolfram.com/mathematica/