## Remote Robot

Remote Robot can help you to interact with remote machine by Java Robot.

> * Do you have problems of interaction with browser's native popups which can't be interacted with by Selenium ?
> * Use RemoteJavaRobot !

> * Are you want to interact with screen on remote machine (get screenshots / click by mouse or use any another actions provided by Java Robot) ?
> * Use RemoteJavaRobot !

RemoteJavaRobot is the most helpfull for you if you write tests with Java and Selenoid. In this case you can use our docker images with browsers for Selenoid with installed RemoteJavaRobot.

### Use variants
**RemoteRobot** can be used in 2 ways:
* Standalone mode
* Selenoid integration

# Getting Started 

## Standalone mode

## Selenoid integration

### Getting Started 
You can use **RemoteRobot** by 2 ways:
 - [run **remote-robot-server** directly on remote host to interact with it](https://github.com/jaqat/remoterobot/wiki/DIrect-using-RemoteRobot's-server)
 - [use custom Selenoid images with integrated **RemoteRobot**](https://github.com/jaqat/remoterobot/wiki/Selenoid-integration)

### Docker-images
For integration with Selenoid (GGR) you can use prebuild [docker-images](https://hub.docker.com/u/remoterobot).
These docker-images based on original Selenoid's images with pre-installed Java and RemoteRobot's server.

**For example:** 

Docker image **remoterobot/selenoid_firefox_64.0:v0.1** based on **selenoid/firefox:64.0** docker image with  **RemoteRobot** ver **0.1.X**.

