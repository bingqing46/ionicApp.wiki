1.download nodes && install.  
2. npm install cordova -g.  
3.npm install ionic -g.  
4. cd usr/develop/ionic.  
5. ionic start myApp.  
6. ionic cordova platform add iOS(ionic cordova platform add browser).  
7. modify name in myApp/config.xml.  

先不要build，先remove掉自带的webview插件，然后再add，再build
8. ionic cordova build ios.  


plugins:
cordova plugin add cordova-plugin-wkwebview-engine.  
cordova plugin add https://github.com/apache/cordova-plugins#local-webserver.  
cordova plugin add wifiwizard.  
cordova plugin add cordova-background-geolocation-lt  
cordova plugin add cordova-plugin-backbutton.  
cordova plugin add cordova-plugin-camera.   
cordova plugin add cordova-plugin-file-transfer.   
cordova plugin add cordova-plugin-geolocation.   
cordova plugin add cordova-plugin-http.   
cordova plugin add cordova-plugin-image-picker.   
cordova plugin add cordova-plugin-network-information.  
cordova plugin add ionic-plugin-keyboard.   
安装phonegap-plugin-push  
pod setup.   
schame 选择libpods-Deepwiser，构建
cordova plugin add phonegap-plugin-push. 


  
npm config get registry



1.cordova plugin add cordova-plugin-wkwevview-engine.  
2. cordova plugin https://github.com/apache/cordova-plugins#local-webserver.   
3.do config reference to local-webserver's readme file. 

cordova wkwebview 
cordova plugin add https://github.com/apache/cordova-plugins.git#wkwebview-engine-localhost 

https://issues.apache.org/jira/browse/CB-12863

2017/12/31  add libcocoaLumberjack.a, 不需要framework，否则会报错