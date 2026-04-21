# test_rv
A repo to test how easy or difficult it is to work with rv

## Build a container setup that comes with R and rv

Paste again into the console:

```bash
mkdir -p .devcontainer && cat > .devcontainer/devcontainer.json << 'EOF'
{
    "image": "ghcr.io/rocker-org/devcontainer/r-ver:4",
    "features": {
        "ghcr.io/rocker-org/devcontainer-features/r-apt:latest": {},
        "ghcr.io/rocker-org/devcontainer-features/rstudio-server:latest": {}
    },
    "customizations": {
        "vscode": {
            "extensions": [
                "REditorSupport.r"
            ]
        }
    },
    "forwardPorts": [8787],
    "portsAttributes": {
        "8787": {
            "label": "RStudio Server",
            "onAutoForward": "notify"
        }
    },
    "postCreateCommand": "curl -sSL https://raw.githubusercontent.com/A2-ai/rv/refs/heads/main/scripts/install.sh | bash"
}
EOF
```

Press `Ctrl+Shift+P` and type `Codespaces: Rebuild Container`. 
Now we have to test if everything is available.

```bash
R --version
rv --version
```