# Installation Guide

## Prerequisites

Before installing Addarr, ensure you have:
- Python 3.7 or higher installed
- Sonarr and/or Radarr set up and running
- A Telegram account
- Docker (optional, for Docker installation)

## Installation Methods

### Method 1: Docker Installation (Recommended)

1. Pull the Docker image:
```bash
docker pull cyneric/addarr
```

2. Create a directory for Addarr configuration:
```bash
mkdir -p /path/to/config
```

3. Run the container:
```bash
docker run -d \
  --name=addarr \
  -v /path/to/config:/config \
  --restart unless-stopped \
  cyneric/addarr
```

### Method 2: Manual Installation

1. Clone the repository:
```bash
git clone https://github.com/Cyneric/Addarr.git
cd Addarr
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

3. Copy the example configuration:
```bash
cp config.ini.example config.ini
```

## Creating a Telegram Bot

1. Open Telegram and search for "@BotFather"
2. Start a chat and send `/newbot`
3. Follow the prompts to create your bot
4. Save the API token provided by BotFather

## Next Steps

After installation:
1. Proceed to the [Configuration](Configuration) guide to set up your bot
2. Configure your Sonarr/Radarr connection details
3. Start the bot and begin using it

## Updating Addarr

### Docker Update
```bash
docker pull cyneric/addarr
docker stop addarr
docker rm addarr
# Run the container again with the same command as installation
```

### Manual Update
```bash
cd Addarr
git pull
pip install -r requirements.txt
```