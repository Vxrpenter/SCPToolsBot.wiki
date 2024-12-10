## Windows Installation

1. Download the `.jar` file from the latest **STABLE** release
2. Install `JDK-23` or higher from [Oracles Offical Website](https://www.oracle.com/java/technologies/downloads/#jdk23-windows) and run through the installer
> Check if the installation was succesfull by opening the cmd and typing `java --version`
3. Run the jar using
```console
> java -jar <filename>
```
4. The process will automatically crash and create two new folders called `configs` and `translations`. Go into the `configs` folder and edit the `config.yml` file
5. After putting in required info start the bot again and it should be running

## Linux Installation
For a detailed jdk installation guide on linux distros, please follow this guide here [here](https://docs.oracle.com/en/java/javase/23/install/installation-jdk-linux-platforms.html#GUID-737A84E4-2EFF-4D38-8E60-3E29D1B884B8)

1. Install latest release
```console
$ wget <link to latest version>
```

2. Check if jdk is installed
```console
$ java --version
```

### Run Bot with GNU Screen
Screen comes pre-installed with most linux distros but if it isn't then get more info [here](https://www.gnu.org/software/screen/manual/screen.html)
```console
$ screen java -jar <file>
```

### Run Bot with Tmux
Make sure you have tmux installed before running, more info [here](https://github.com/tmux/tmux/wiki/Installing)
```console
$ tmux
```
then...
```console
$ java -jar <file>
```

## Customizing Startups

- Use`-Xmx4G` to limit the memory usage. You can change the number to whatevery you like. Just make sure that you dont give the process more ram than your system offers. You can also use `M` instead of `G` to limit using megabytes instead of gigabytes
- Use`-Xms4G` to set the minimum memory usage. You can change the number to whatevery you like. You can also use `M` instead of `G` to limit using megabytes instead of gigabytes

## Examples

### Windows

```console
> java -Xmx4G -jar <file>
```

> <h4>or...</h4>

```console
> java -Xms1024M -Xmx6G -jar <file>
```

### Linux

```console
$ screen java -Xmx4G -jar <file>
```
> <h4>or...</h4>

```console
$ tmux
```

then...

```console
$ java -Xmx4G -jar <file>
```