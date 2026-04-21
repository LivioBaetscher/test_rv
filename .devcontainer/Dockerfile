# Use the official Rocker RStudio image which has
# R AND RStudio Server already baked in.
FROM rocker/rstudio:4

# Set an environment variable so RStudio Server
# doesn't require a password in our Codespace.
# ENV sets a variable inside the container permanently.
ENV DISABLE_AUTH=true

# RUN executes a shell command when the image is being built.
# Here we make sure all Ubuntu packages are up to date.
# And we install git-lfs
RUN apt-get update && apt-get upgrade -y \
    && apt-get install -y git-lfs \
    && git lfs install

# EXPOSE tells Docker that this container will
# use port 8787. This is where RStudio listens.
EXPOSE 8787