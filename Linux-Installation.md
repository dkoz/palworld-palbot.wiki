## Install Dependencies
1. Update the package list.
```
sudo apt update
```
2. Install the dependencies.
```
sudo apt install python3.10 python3.10-venv python3.10-dev git virtualenv nano
```

## Installation (Linux)

1. Create a new user and switch to it.a
```
sudo adduser palbot
sudo usermod -aG sudo palbot
su - palbot
```
2. Clone the Palworld bot repository with the following commands
```
git clone https://github.com/dkoz/palworld-bot
cd palworld-bot
```
3. Now you need to create a virtual env and install the requirements.
```
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt
```
4. Configure the environment variables and server configuration.
```
cp .env.example .env
nano .env
```
5. Configure the server configuration
```
cp data/config.json.example data/config.json
nano data/config.json
```
6. Now run the bot.
```
python main.py
```

## Setting up auto-restart using systemd
1. Create a service file.
```
sudo nano /etc/systemd/system/palbot.service
```
2. Paste the following contents and save the file.
Shortcuts: `ctrl+o` and hit enter, then `ctrl+x` to exit.
```
[Unit]
Description=Palworld Bot
After=network.target

[Service]
User=palbot
Group=palbot
WorkingDirectory=/home/palbot/palworld-bot
ExecStart=/home/palbot/palworld-bot/venv/bin/python -u main.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```
3. Reload systemd configuration.
```
sudo systemctl daemon-reload
```

4. Enable the service, then start it.
```
sudo systemctl enable palbot.service
sudo systemctl start palbot.service
```

5. Then check the status of the Palworld bot or journal logs.
```
sudo systemctl status palbot.service
sudo journalctl -eu palbot.service
```

## Updating the bot
1. Switch to the bot user and cd into the directory.
```
su - palbot
cd palbworld-bot
```

2. Pull the latest changes and run the requirements again.
```
git pull
source venv/bin/activate
pip install -r requirements.txt
```

3. Restart the bot and verify that it's running.
```
sudo systemctl restart palbot.service
sudo systemctl status palbot.service
sudo journalctl -eu palbot.service
```