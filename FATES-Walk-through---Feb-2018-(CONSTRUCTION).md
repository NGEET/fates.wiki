## Introduction to Running FATES - FATES Tutorial February 2018

***

### Materials:   
1. A super-computer
2. Modest computational allocation
2. The “FATESTutorialPacket_Feb2018.tgz” packet
3. Terminal connection with either:
    * X-windows connection
    * Ability to scp/sftp (transfer files back to your lappy)

***

### Notes:

***

### Walk-through:

Connect to Cheyenne/Cori/etc:
```
ssh -XC <user-name>@cheyenne.ucar.edu
ssh -XC <user-name>@cori.nersc.gov
```
Find FATESTutorialPacket_Feb2018.tgz and copy to your personal folder, if low on space, use scratch space.
	
Cheyenne: 
```
du -h /path/FATESTutorialPacket_Feb2018.tar
cp /path/FATESTutorialPacket_Feb2018.tar ~/
tar -xvf ~/FATESTutorialPacket_Feb2018.tar 
```
Cori:
```
/path/FATESTutorialPacket_Feb2018.tar
cp /path/FATESTutorialPacket_Feb2018.tar ~/
tar -xvf ~/FATESTutorialPacket_Feb2018.tar
```

Look through contents of packet.

cd FatesTutorial_Feb2018
ls 
