## Remote Robot

Remote Robot can help you to interact with remote machine by Java Robot.

> * Do you have problems of interaction with browser's native popups which can't be interacted with by Selenium ?
> * Use RemoteJavaRobot !

> * Are you want to interact with screen on remote machine (get screenshots / click by mouse or use any another actions provided by Java Robot) ?
> * Use RemoteJavaRobot !

RemoteJavaRobot is the most helpfull for you if you write tests with Java and Selenoid. In this case you can use our docker images with browsers for Selenoid with installed RemoteJavaRobot.
### Getting Started 
You can use **RemoteRobot** by 2 ways:
 - run **remote-robot-server.jar** directly on remote host to interact with it
 - use specific Selenoid images with integrated **RemoteRobot**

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

### Docker-images
For integration with Selenoid (GGR) you can use prebuild [docker-images](https://hub.docker.com/u/remoterobot).
These docker-images based on original Selenoid's images with pre-installed Java and RemoteRobot's server.

**For example:** 

Docker image **remoterobot/selenoid_firefox_64.0:v0.1** based on **selenoid/firefox:64.0** docker image with  **RemoteRobot** ver **0.1.X**.

