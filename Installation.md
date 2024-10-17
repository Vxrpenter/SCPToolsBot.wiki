## Windows Installation

1. Download the `.jar` file from the latest **STABLE** release
2. Install `JDK-17` or higher from [Oracles Offical Website](https://www.oracle.com/java/technologies/downloads/#jdk23-windows) and run through the installer
> Check if the installation was succesfull by opening the cmd and typing `java --version`
3. Run the jar using `java -jar <filename>`
4. The process will automatically crash and create two new folders called `configs` and `translations`. Go into the `configs` folder and edit the `config.yml` file
5. After putting in required info start the bot again and it should be running

## Linux Installation
For a detailed jdk installation guide on linux distros, please follow this guide here [here](https://docs.oracle.com/en/java/javase/23/install/installation-jdk-linux-platforms.html#GUID-737A84E4-2EFF-4D38-8E60-3E29D1B884B8)

1. Install latest release `wget https://github.com/Vxrpenter/SCPToolsBot/releases/download/v.0.1.0/SCP_Tools-0.1.0-UNSTABLE-all.jar`
2. Check if jdk is installed `java --version`

**Run Bot with Screen - `screen java -jar <file>`**

**Run Bot with Tmux - `tmux` - then startup using `java -jar <file>`**

## Customizing Startups

- Use`-Xmx4G` to limit the memory usage. You can change the number to whatevery you like. Just make sure that you dont give the process more ram than your system offers. You can also use `M` instead of `G` to limit using megabytes instead of gigabytes
- Use`-Xms4G` to set the minimum memory usage. You can change the number to whatevery you like. You can also use `M` instead of `G` to limit using megabytes instead of gigabytes

Examples
---
**Windows**

`java -Xmx4G -jar <file>`

`java -Xms1024M -Xmx6G -jar <file>`

**Linux**

`screen java -Xmx4G -jar <file>`

`tmux` - `java -Xmx4G -jar <file>`
