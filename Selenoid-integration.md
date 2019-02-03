If you use **Selenoid (GGR)** to run web-tests in containers' browsers - you can use our pre-build docker-images with RemoteRobot installed.

Docker-images with **RemoteRobot** you can find [here](https://hub.docker.com/u/remoterobot).

Severral steps to inetrate with Selenoid:
1. Edit your **browsers.json** config file to use docker-images with **RemoteRobot**:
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
2. (Re)Start Selenoid with updated **browsers.json** config file.
3. Add dependency to your project:

4. Get instance of **RemoteRobot** in your code:
```
URL selenoidUrl = new URL("http://selenoid:4444");
RemoteWebDriver remoteWebDriver = new RemoteWebDriver(selenoidUrl, new ChromeOptions().merge(capabilities))
// ...
RemoteRobot remoteRobot = SelenoidUtils..getRemoteRobot(selenoidUrl, remoteWebDriver);
remoteRobot.mouseClick(100, 100, InputEvent.BUTTON1_DOWN_MASK);
```