1.download nodes && install.  
2. npm install cordova -g.  
3.npm install ionic -g.  
4. cd usr/develop/ionic.  
5. ionic start myApp.  
6. ionic platform add iOS(ionic cordova platform add browser).  
7. modify name in myApp/config.xml.  
8. ionic build ios.  


plugins:
cordova plugin add cordova-plugin-wkwebview-engine
cordova plugin add https://github.com/apache/cordova-plugins#local-webserver
cordova plugin add WifiWizard

1.cordova plugin add cordova-plugin-wkwevview-engine.  
2. cordova plugin https://github.com/apache/cordova-plugins#local-webserver.   
3.do config reference to local-webserver's readme file. 

cordova wkwebview 
cordova plugin add https://github.com/apache/cordova-plugins.git#wkwebview-engine-localhost 