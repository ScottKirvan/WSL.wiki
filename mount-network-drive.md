How to Mount Windows Network Drives in WSL
1. Note the letter of the network drive that you would like to map in WSL. We will use M: in this example.
1. Create a new folder for that drive letter under /mnt if it does not already exist. ( ex: mkdir /mnt/m )
1. Mount the drive with sudo mount -t drvfs M: /mnt/m.