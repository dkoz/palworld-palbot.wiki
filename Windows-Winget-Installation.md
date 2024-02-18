## Requirements
- Python 3.10+
- Notepad++ (Optional)
- Winget

## Installation (Windows Winget)
> Guide created by pullchocks
1. Install the necessary packages using powershell.
> Use `⊞ Win + R` keys to open the `Run` window, then type `Powershell`.
```
winget install -e --id Notepad++.Notepad++
winget install -e --id Python.Python.3.10
winget install --id Git.Git
```
2. Make a directory for your bot.
```
mkdir "C:\palbot"; cd "C:\palbot"
```
3. Clone the repository.
```
git clone https://github.com/dkoz/palworld-bot
cd palworld-bot
```
4. Create the virtual environment and activate it.
```
python -m venv venv
venv\Scripts\activate.bat
```
5. Install the Python dependencies and packages.
```
python -m pip install -r requirements.txt
python -m pip install setuptools
```
6. Configure the environment variables and server config.
```
cp .env.example .env
notepad .env
cp data\config.json.example data\config.json
notepad data/config.json
```
7. Run the bot.
```
python main.py
```

## Updating the Bot
1. Pull the latest update using git in Powershell.
> Use `⊞ Win + R` keys to open the `Run` window, then type `Powershell`.
```
cd C:\palbot\palworld-bot
git pull
```
2. Run the virtual environment and update the dependencies.
```
venv\Scripts\activate.bat
python -m pip install -r requirements.txt --upgrade
```
3. Update your configurations accordingly.
```
notepad .env
notepad data\config.json
```
4. Run the updated bot.
```
python main.py
```

## Create Windows Service (Coming Soon)