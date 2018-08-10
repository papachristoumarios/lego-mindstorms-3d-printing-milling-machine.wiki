# Setup LeJOS NXJ

Below a guide for setting up LeJOS NXJ v.0.9 on Linux (Ubuntu 12.04) is demonstrated*

# Dependencies

### JDK (Java Development Kit)

A major depencency for LeJOS to operate is JDK. Obtain it by:

```
$ sudo apt-get install openjdk-6-jdk
```

## LibUSB - bluecove

Obtain LibUSB by:

```
$ sudo apt-get install libusb-dev
```

#### Setup driver

*Setting up a catholic system setting for the driver is highly recommended*

1. Create a file:
2. ```
   $ sudo nano /etc/udev/rules.d/70-lego.rules
   ```

3. Add in:
4. ```
   # Lego NXT brick in normal mode
   SUBSYSTEM=="usb", DRIVER=="usb", ATTRS{idVendor}=="0694", ATTRS{idProduct}=="0002", GROUP="lego", MODE="0660"
   # Lego NXT brick in firmware update mode (Atmel SAM-BA mode)
   SUBSYSTEM=="usb", DRIVER=="usb", ATTRS{idVendor}=="03eb", ATTRS{idProduct}=="6124", GROUP="lego", MODE="0660"
   ```

5. Save
6. Add a new group called "lego"
7. ```
   $ sudo groupadd lego
   ```

8. Add your user to "lego" group
9. ```
   $ sudo gpasswd -a <user> lego
   ```

10. Reboot

# Obtain LeJOS

1. 'cd' in your home directory
2. ```
   $ cd /home/<user>
   ```

3. Download LeJOS (0.9.1beta)
4. ```
   $ wget http://sourceforge.net/projects/lejos/files/lejos-NXJ/0.9.1beta/leJOS_NXJ_0.9.1beta-3.tar.gz 
   ```

5. Untar it in /opt and rename
6. ```
   $ sudo tar xvf leJOS_NXJ_0.9.1beta-3.tar.gz /opt/ && cd /opt && sudo mv leJOS_NXJ_0.9.1beta-3/ leJOS_NXJ/
   ```

7. Build
8. ```
   $ cd /opt/leJOS_NXJ/build && ant
   ```

# Environment variables

leJOS NXJ needs to know the locations of *java* and *javac*. There are several possibilities to achieve that: (1) add the bin directory of the JDK to your *PATH* environment variable so that commands such as java and javac can be called from a command prompt or (2) set the *LEJOS_NXT_JAVA_HOME* environment variable to the directory of an installed JDK. Note that you can use JAVA_HOME instead of *LEJOS_NXT_JAVA_HOME*, however setting *JAVA_HOME* might intefere with other applications.

Furthermore, the *NXJ_HOME* variable should be set to the directory where leJOS NXJ is installed. It allows other applications, e.g. the Ant scripts, to locate the leJOS Development Kit. Also, for easy exececution of the leJOS commands on the command line, the bin folder of the leJOS distribution should be added to the *PATH* variable.

Examples:

#### in /etc/profile

```
$ sudo nano /etc/profile
```

```
variable=location
```

| Variable            | Value                                        | Examples                                                    |
| ------------------- | -------------------------------------------- | ----------------------------------------------------------- |
| NXJ_HOME            | The folder you installed leJOS NXJ into      | /opt/leJOS_NXJ                                              |
| LEJOS_NXT_JAVA_HOME | The folder where the JDK is installed        | /opt/sun-jdk-1.6.0.30 *or* /usr/lib/jvm/java-6-sun-1.6.0.06 |
| PATH                | Prepend the bin of the leJOS Development Kit | opt/leJOS_NXJ/bin:$PATH                                     |

## Using Eclipse IDE Plugin

[Click here](https://web.archive.org/web/20160121072036/http://lejos.sourceforge.net/nxt/nxj/tutorial/Preliminaries/UsingEclipse.htm).

# Flash Firmware

1. Connect your NXT via USB to the PC
2. Power on
3. Execute
4. ```
   nxtflashg
   ```

5. Tada!

# Troubleshooting

1. You must reset your NXT Intelligent Brick by pushing the small button at the rear of it with a screwdriver, unless you're able to flash the leJOS firmware.