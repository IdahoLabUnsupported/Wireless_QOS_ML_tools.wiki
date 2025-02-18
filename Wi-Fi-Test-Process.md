### Documentation Links:

[Router Software (OpenWrt)](https://openwrt.org/)

### Environment Setup:

We used eight Raspberry Pi 3 b+'s and one Intel NUC 12 Pro Mini with the Raspberry Pis connected wirelessly to a router (We used a Netgear Nighthawk r8000) which was connected via ethernet to the Intel Nuc for our tests.

Click on the link for the hardware setup instructions below:

[Raspberry Pi](https://github.com/IdahoLabUnsupported/Wireless_QOS_ML_tools/wiki/Pi-Setup)

[Intel Nuc](https://github.com/IdahoLabUnsupported/Wireless_QOS_ML_tools/wiki/Intel-Nuc-Setup)

[Router](https://openwrt.org/toh/netgear/r8000)

## Test Process

Note: Commands to run are in bold

#### Setup the Nuc(s) and Pi cluster

1. Setup the Nuc, router and Pi cluster Connect everything to power – the Nuc, router, Pi cluster, and external hard drive adapter.
   1. Connect the external hard drive to the Nuc.
   2. Connect the Nuc to the router with an ethernet cable through the USB hub.
   3. Place the Pi cluster away from the router at the distance required for the test.\
      We tested the following distances: 1ft, 5ft, 10ft, 20ft.
2. Check that Pi cluster is connected to the network.
   1. On the Nuc, open browser and go to 192.168.1.1
   2. Login as root with password (setup router)
   3. Go to network =\> wireless and check that all 8 Pis are in the list at the bottom. (The Pi IP addresses range from 192.168.1.100 to 192.168.1.107)

      Note: If you use other Ip addresses you may need to edit the following scripts to reflect the change: run_tests_parrallel, run_test, etc...
   4. If the Pis are not connected:
      1. It is likely that the router configuration does not match what the Pis are looking for. (E.g. the Pis are set to connect to a network that has no encryption set but the router has encryption on, or vise versa.).
      2. On the same web page, under Wireless Overview, check the network with your routers SSID:
      3. If the network is set to encryption: none, change it to WPA.
      4. If the network has any encryption enabled, change it to None.
      5. Make sure to save and apply any changes, then wait a minute and see if the Pis connect.
3. Start the download file server on the Nuc
   1. Open a new shell tab
   2. Run the following commands:

      ```
      cd /home/fs/ldrd/files
      sudo python3 -m http.server 80
      ```
4. Start the upload file server on the Nuc
   1. Open a new shell tab
   2. Run the following commands:

      ```
      cd /home/fs/ldrd/upload
      sudo python3 -m uploadserver 8000
      ```
   3. keep both tabs open until all tests are complete
5. Check that the data directory was backed up and emptied from the previous runs so that we do not get mingled data(see step 8)
6. Run all tests from the Nuc
   1. Open a new shell tab
   2. Run the following commands:

      ```
      cd /home/fs/ldrd/scripts
      ./run_tests_parallel.sh -s 1 -e 40 -p 8
      ```
      1. \-s is the configuration ID we are starting at
      2. \-e is the configuration ID we are ending at
      3. \-p is the maximum number of concurrent raspberry Pis to use
7. Once all tests are complete
   1. Generate the summary csv files on the Nuc
      1. Open a new shell tab
      2. Run the following commands:

         ```
         cd /home/fs/ldrd/scripts 
         ./process_configuration_range.sh -s 1 -e 40 -i /media/fs/qos_ldrd_data/(#)ft/run(#) -o /media/fs/qos_ldrd_data/(#)ft/summary_files/
         ```
         1. \-s is the configuration ID we are starting at
         2. \-e is the configuration ID we are ending at
         3. \-i is the input directory
         4. \-o is the output directory
      3. Once the script is finished, spot check a few directories in **/home/fs/ldrd/data/** for summary.csv files.
8. Backup the data and empty the directory
   1. Mount the external drive if it is not already mounted (**ls /media/fs/qos_ldrd_data**)
   2. Make a new directory on the external drive for the test distance (if one doesn’t already exist)
   3. Make a new directory for the run # underneath the distance directory (e.g. the first time we run tests at 5ft, the directory structure will be **/media/fs/qos_ldrd_data/5ft/run1**, the second time will be run2, etc.)
   4. Copy all data from **/home/fs/ldrd/data/\*** into the new run directory you created.
   5. Delete all data inside **/home/fs/ldrd/data/**