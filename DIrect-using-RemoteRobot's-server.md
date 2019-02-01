You can use server and client of RemoteRobot directly:
1. Download **remote-robot-server.jar** and run it on remote host with command:
> java -jar /remote-robot-server.jar 5555 
2. Add dependency in your project:
>         <dependency>
>             <groupId>com.github.jaqat.remoterobot</groupId>
>             <artifactId>client</artifactId>
>             <version>${version}</version>
>         </dependency>
3. In you code create RemoteRobot instance:
> URL machineWithRemoteRobotServerUrl = new URL("http://remote-host:5555")
> RemoteRobot robot = RemoteRobot(remoteHostWithRemoteRobotServerUrl);
4. And use available actions with remote machine:
> remoteRobot.mouseClick(100, 200, InputEvent.BUTTON1_DOWN_MASK);

> remoteRobot.pressKey(VK_T);

> Color color = remoteRobot.getPixelColor(100, 200);

> remoteRobot.captureScreen("/home/user/screenshots/ScreenshotOfRemoteScreen.png");
