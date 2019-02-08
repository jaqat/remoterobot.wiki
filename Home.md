# Remote Robot
Remote Robot can help you to interact with remote machine by Java Robot.

> * Do you have problems of interaction with browser's native popups which can't be solved by Selenium ?
> * Use RemoteJavaRobot !

> * Do you want to interact with screen on remote machine (get screenshots / click by mouse or use any another actions provided by Java Robot) ?
> * Use RemoteJavaRobot !

RemoteJavaRobot is the most helpfull for you if you write tests with Java and Selenoid. In this case you can use our docker images with browsers for Selenoid with installed RemoteJavaRobot.

### Available features
**RemoteRobot** supports the following options:
* mouse click
* key press
* getting pixel's color
* getting screenshot

### Usage
**RemoteRobot** can be used in 2 ways:
* **Standalone mode** (manually start RemoteRobot's server on remote host)
* **Selenoid integration** (use Selenoid images with installed RemoteRobot)

# Getting Started 

## Standalone mode
You need to choose _standalone mode_ if there is a remote host that you want to interacting with
1. Download **remote-robot-server.jar** (from attached files in releases) and run it on remote host with command:
> java -jar /remote-robot-server.jar 5555 
2. Add dependency in your project:
>         <dependency>
>             <groupId>io.github.jaqat.remoterobot</groupId>
>             <artifactId>client</artifactId>
>             <version>${version}</version>
>         </dependency>
3. Сreate RemoteRobot instance in you code:
> URL machineWithRemoteRobotServerUrl = new URL("http://remote-host:5555")
> RemoteRobot robot = RemoteRobot(remoteHostWithRemoteRobotServerUrl);
4. And use available actions with remote machine:
> remoteRobot.mouseClick(100, 200, InputEvent.BUTTON1_DOWN_MASK);

> remoteRobot.pressKey(VK_T);

> Color color = remoteRobot.getPixelColor(100, 200);

> remoteRobot.captureScreen("/home/user/screenshots/ScreenshotOfRemoteScreen.png");


## Selenoid integration
If you use **Selenoid (GGR)** to run web-tests in browsers into docker-containers - you can use our pre-build docker-images with RemoteRobot installed.

More information about Selenoid you can find [here](http://github.com/aerokube/selenoid).

1. Edit your Selenoid's  **browsers.json** config file to use docker-images with **RemoteRobot** (note the additional option **publishAllPorts**):
```json
{
  "firefox": {
    "default": "64.0",
    "versions": {
      "64.0": {
        "image": "remoterobot/selenoid_firefox_64.0:v0.1",
        "port": "4444",
        "path": "/wd/hub",
        "publishAllPorts": true
      }
    }
  },
  "chrome": {
    "default": "72.0",
    "versions": {
      "72.0": {
        "image": "remoterobot/selenoid_chrome_72.0:v0.1",
        "port": "4444",
        "path": "/",
        "publishAllPorts": true
      }
    }
  }
}
```
2. Start Selenoid with updated **browsers.json** config file.
3. Add dependency to your project:
```xml
   <dependency>
        <groupId>com.github.jaqat.remoterobot</groupId>
        <artifactId>client</artifactId>
        <version>${version}</version>
    </dependency>
```
4. Сreate RemoteRobot instance in you code:
```
URL selenoidUrl = new URL("http://selenoid:4444");
RemoteWebDriver remoteWebDriver = new RemoteWebDriver(selenoidUrl, new ChromeOptions().merge(capabilities))
// ...
RemoteRobot remoteRobot = SelenoidUtils..getRemoteRobot(selenoidUrl, remoteWebDriver);
remoteRobot.mouseClick(100, 100, InputEvent.BUTTON1_DOWN_MASK);
```

# Selenoid Images with RemoteRobot
You can find docker-images with **RemoteRobot** [here](https://hub.docker.com/u/remoterobot). They are based on original Selenoid images with installed JRE 8 and RemoteRobot server.

There is a naming policy of our docker-images:
```
remoterobot/selenoid_<browser><browser_version>:v<RemoteRobot_server_version>
```
for example:
  Docker-image **remoterobot/selenoid_chrome_72.0:v0.1** contains: 
* browser Chrome v 72.0 (based on original Selenoid's docker-image selenoid/chrome:72.0 )
* RemoteRobot's server v 0.1

#### There is no **_latest_** tag for RemoteRobot containers !!! 
Because you have to use Java-client and docker-images with identical Major.Minor version for compatibility. So you can decide which version of the server you are using.

