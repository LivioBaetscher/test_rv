# Use the official Rocker RStudio image which has
# R AND RStudio Server already baked in.
FROM rocker/rstudio:4

# Set an environment variable so RStudio Server
# doesn't require a password in our Codespace.
# ENV sets a variable inside the container permanently.
ENV DISABLE_AUTH=true

# RUN executes a shell command when the image is being built.
# Here we make sure all Ubuntu packages are up to date.
# And we install git-lfs + system dependencies + rv in one layer
# mv puts rv into /usr/local/bin = system-wide
RUN apt-get update && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        git-lfs \
        curl \
    && git lfs install \
    && curl -sSL https://raw.githubusercontent.com/A2-ai/rv/refs/heads/main/scripts/install.sh \
        | HOME=/root bash \
    && mv /root/.local/bin/rv /usr/bin/rv \
    && chmod +x /usr/bin/rv \
    && ln -s /usr/local/bin/R /usr/bin/R \
    && ln -s /usr/local/bin/Rscript /usr/bin/Rscript \
    && rv --version
    
# Allow the rstudio user to run sudo without a password.
# Needed because devcontainer.json sets remoteUser to "rstudio",
# so the VS Code terminal (and postAttachCommand) runs as that
# user instead of root, and "sudo rstudio-server start" would
# otherwise prompt for a password rocker generates internally
# that we never see.
RUN echo "rstudio ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/rstudio-nopasswd \
    && chmod 0440 /etc/sudoers.d/rstudio-nopasswd

# EXPOSE tells Docker that this container will
# use port 8787. This is where RStudio listens.
EXPOSE 8787