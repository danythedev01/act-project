# Overview

## Running github workflows

```bash
# Run the workflow manually (workflow_dispatch)

act -P ubuntu-latest=catthehacker/ubuntu:act-latest workflow_dispatch -W .github/workflows/hello-python.yml

```

## Act installation

```bash
# --- Detect if 'act' is an alias or function ---
type -a act
alias act 2>/dev/null || true

# --- Remove alias or function for the current session ---
unalias act 2>/dev/null || true     # Remove alias if it exists
unset -f act 2>/dev/null || true    # Remove function if it exists

# --- Comment out persistent alias/function definitions in common shell config files ---
sed -i.bak '/alias[[:space:]]\+act=/ s/^/#/' ~/.zshrc ~/.bashrc ~/.zprofile ~/.profile 2>/dev/null
sed -i.bak '/^[[:space:]]*act()[[:space:]]*{/ s/^/#/' ~/.zshrc ~/.bashrc ~/.zprofile ~/.profile 2>/dev/null

# --- Ensure ~/.local/bin is in PATH for both zsh and bash ---
printf '\n# Add ~/.local/bin to PATH for act\nexport PATH="$HOME/.local/bin:$PATH"\n' \
  | tee -a ~/.zshrc -a ~/.bashrc >/dev/null

# --- Reload shell configuration and clear command hash cache ---
# For Zsh:
source ~/.zshrc && rehash
# For Bash:
source ~/.bashrc && hash -r

# --- Verify that 'act' now points to the global binary ---
type -a act
command -v act
act --version

```