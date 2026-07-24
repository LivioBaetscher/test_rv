# rv-rstudio_container
A repo that contains a Container running rv and RStudio.
This repo allows to play around with the rv-tool.

## Build a container setup that comes with R, RStudio, and  rv

- If run from GitHub Codespace, the `devcontainer.json` defines that VS Code should automatically sart upt the Docker image.
- If the Docker file is used on a local Computer (with Docker on it) the following commands can be used 
```
docker build -t rv-rstudio .
docker run --rm -p 8787:8787 -v "$(pwd)":/home/rstudio/rv-rstudio_contaainer rv-rstudio
```

### Login to RStudio

- User: rstudio
- PW: rstudio
