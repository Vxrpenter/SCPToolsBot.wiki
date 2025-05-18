There are 3 ways of installing the bot. After following this installation guide, it would be good if you looked at the [Setup Guide](https://github.com/Vxrpenter/SCPToolsBot/wiki/Setup) that guides you through configuration etc.

## 1. Installing with Installer <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg"/>

There's an installation script that is updated with every release. Just head to the latest release and download the `installer.sh`. After downloading the installer, give it the right permissions and execute it.

```sh
chmod +x installer.sh

sudo ./installer.sh
```

## 2. Installing from Release <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg"/> <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original.svg"/>

You can always head to the latest release and download the `.jar` that contains the bot. Just make sure you have java 22 or higher installed and you are good to go.

```sh
sudo java -jar <file.jar>
```

## 3. Running with Docker <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg"/> <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original.svg"/>

> [!NOTE]
> The image itself, that it provided on [docker hub](https://hub.docker.com/repository/docker/vxrpenter/scptoolsbot) can run without a compose file, but will not work, due to the missing configuration bind. You have to download the compose config, as well as the `.env` to run the bot.

Make sure you have docker, as well as docker compose installed on your system. If docker is not running, activate it with `sudo systemctl start docker` (linux)

You can just download the `docker-compose.yml` and `.env` file and run docker compose to start up the image.If you want to change the bind location of the configs, go into the `.env` file and change the location to whatever you like.

```sh
mkdir ScpToolsBot

cd ScpToolsBot

curl -L https://raw.githubusercontent.com/Vxrpenter/SCPToolsBot/blob/master/docker-compose.yml

curl -L https://raw.githubusercontent.com/Vxrpenter/SCPToolsBot/blob/master/.env

sudo docker compose up
```

If you want to build the image yourself you have to clone the repository and change the `docker-compose.yml` to this.

```yml
services:
  bot:
    build: .
    ports:
      - "8080:8080"
    volumes:
      - ${CONFIG_PATH}/SCPToolsBot/:/bot/SCPToolsBot/
```

## 4. Building from Source <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg"/> <img width="20" height="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original.svg"/>

When you want the latest version that is available not even for release you can build from source. This means that you will need to clone the GitHub repository and compile it to a `.jar` file. You can find the build in the `/build/libs/` folder.

```sh
git clone https://github.com/Vxrpenter/SCPToolsBot

cd SCPToolsBot

chmod +x gradlew
./gradlew shadowjar
```