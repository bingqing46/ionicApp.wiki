发现xcode发现不了真机，采用如下方法可以解决：
1. Quit Xcode
2. Disconnect the device
3. In a terminal window, type: `sudo pkill usbmuxd` (it will be restarted again automatically)
4. Restart Xcode
5. Connect the device 