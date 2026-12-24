# pyenv-ui

A Windows desktop application for [pyenv-win](https://github.com/pyenv-win/pyenv-win), built with JavaFX. It lets you manage Python versions without the command line.

## Features

- See the installed Python versions and the ones available to install
- Install a new version
- Switch to another version
- List, install and uninstall packages for the selected version

## Requirements

- Windows with pyenv-win installed
- A JDK, if you build it from source

## Building from source

```bash
cd source
mvnw.cmd clean package
```

The project uses Maven and the JavaFX plugin. The main code is in `source/src/main/java`.

## License

MIT
