# Installation

There are 3 ways of installing the bot. After following this installation guide, it would be good if you looked at the [Setup Guide](https://github.com/Vxrpenter/SCPToolsBot/wiki/Setup) that guides you through configuration etc.

## 1. Installing with Installer <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg"/>

There's an installation script that is updated with every release. Just head to the latest release and download the `installer.sh`. After downloading the installer, give it the right permissions and execute it.

<h4>Giving permissions and executing</h4>

```sh
chmod +x installer.sh

./installer.sh
```

## 2. Installing from Release <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg"/> <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original.svg"/>

You can always head to the latest release and download the `.jar` that contains the bot. Just make sure you have java 22 or higher installed and you are good to go.

<h4>Command to execute to start the bot</h4>

```sh
java -jar <file.jar>
```

## 3. Building from Source <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg"/> <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original.svg"/>

When you want the latest version that is available not even for release you can build from source. This means that you will need to clone the GitHub repository and compile it to a `.jar` file. You can find the build in the `/build/libs/` folder.

```sh
git clone https://github.com/Vxrpenter/SCPToolsBot

cd SCPToolsBot

chmod +x gradlew
./gradlew shadowjar
```