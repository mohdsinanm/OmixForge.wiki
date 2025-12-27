# Installing Nextflow and Docker on Debian/Ubuntu

This guide walks you through installing Nextflow and Docker on Debian-based Linux distributions (Ubuntu, Debian, Linux Mint, etc.).

## Prerequisites

- A Debian/Ubuntu-based Linux system
- sudo privileges
- Internet connection

## Installing Docker

### Step 1: Update Package Index

```bash
sudo apt update
```

### Step 2: Install Required Dependencies

```bash
sudo apt install -y ca-certificates curl gnupg lsb-release
```

### Step 3: Add Docker's Official GPG Key

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

### Step 4: Set Up the Docker Repository

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

**Note:** If you're on Debian (not Ubuntu), replace the repository URL:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Step 5: Install Docker Engine

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Step 6: Verify Docker Installation

```bash
sudo docker run hello-world
```

### Step 7: Add Your User to the Docker Group (Optional)

This allows you to run Docker commands without sudo:

```bash
sudo usermod -aG docker $USER
```

**Important:** Log out and log back in for the group changes to take effect, or run:

```bash
newgrp docker
```

Verify you can run Docker without sudo:

```bash
docker run hello-world
```

## Installing Nextflow

### Step 1: Install Java

Nextflow requires Java 11 or later. Install OpenJDK:

```bash
sudo apt update
sudo apt install -y openjdk-11-jre-headless
```

Verify Java installation:

```bash
java -version
```

### Step 2: Download and Install Nextflow

```bash
curl -s https://get.nextflow.io | bash
```

This downloads the `nextflow` executable to your current directory.

### Step 3: Make Nextflow Accessible System-Wide

Move the executable to a directory in your PATH:

```bash
sudo mv nextflow /usr/local/bin/
```

Or add it to your local bin directory:

```bash
mkdir -p ~/.local/bin
mv nextflow ~/.local/bin/
```

Make sure `~/.local/bin` is in your PATH by adding this to your `~/.bashrc` or `~/.zshrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Then reload your shell configuration:

```bash
source ~/.bashrc
```

### Step 4: Verify Nextflow Installation

```bash
nextflow -version
```

### Step 5: Run a Test Pipeline

```bash
nextflow run hello
```

## Configuration

### Configure Nextflow to Use Docker

Create or edit the Nextflow configuration file `~/.nextflow/config`:

```groovy
docker {
    enabled = true
    runOptions = '-u $(id -u):$(id -g)'
}
```

Alternatively, you can enable Docker per-pipeline by adding this to your pipeline's `nextflow.config`:

```groovy
process {
    executor = 'local'
    container = 'your-container-image'
}

docker {
    enabled = true
}
```

## Troubleshooting

### Docker Permission Denied

If you get a "permission denied" error when running Docker commands, ensure your user is in the docker group and you've logged out and back in.

### Nextflow Command Not Found

Make sure the directory containing the `nextflow` executable is in your PATH. Run `echo $PATH` to verify.

### Java Not Found

Ensure Java 11 or later is installed and accessible. Check with `java -version`.

## Additional Resources

- [[Nextflow Documentation](https://www.nextflow.io/docs/latest/)](https://www.nextflow.io/docs/latest/)
- [[Docker Documentation](https://docs.docker.com/)](https://docs.docker.com/)
- [[Nextflow Patterns](https://nextflow-io.github.io/patterns/)](https://nextflow-io.github.io/patterns/)

## Updating

### Update Docker

```bash
sudo apt update
sudo apt upgrade docker-ce docker-ce-cli containerd.io
```

### Update Nextflow

```bash
nextflow self-update
```

---

**Last Updated:** December 2025