
Add maven dependency
===

```
<dependency>
    <groupId>com.github.teaey</groupId>
    <artifactId>apns4j</artifactId>
    <version>1.0.1</version>
</dependency>
```

Code examples
===

```
        //get a keystore
        KeyStoreWraper keyStoreWrapper = KeyStoreHelper.getKeyStoreWraper("iphone_dev.p12", keyStorePasswd);
        //get apple server with env
        AppleNotificationServer appleNotificationServer = AppleNotificationServer.get(AppleGateway.ENV_DEVELOPMENT);
        //init ssl socket factory
        SecuritySocketFactory socketFactory = SecuritySocketFactory.Builder.newBuilder().appleServer(appleNotificationServer).keyStoreWrapper(keyStoreWrapper).build();
        //create a ssl socket
        SecurityConnection connection = SecurityConnection.newSecurityConnection(socketFactory);
        Assert.assertNotNull(connection);
        //create & init a notify payload
        NotifyPayload notifyPayload = NotifyPayload.newNotifyPayload();
        notifyPayload.alert("" + System.currentTimeMillis());
        notifyPayload.badge(2);
        //notifyPayload.sound("default");
        //notifyPayload.alertBody("Pushed By \\\" apns4j");
        //notifyPayload.alertActionLocKey("Button Text");
        connection.sendAndFlush(deviceTokenString, notifyPayload);
        connection.close();
```