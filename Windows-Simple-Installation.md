## Requirements
* [Python 3.11+](https://www.python.org/downloads/release/python-3119/)
* [Git](https://gitforwindows.org/)

## Installation (Windows)
If `python` from my instructions does not work, try `py` for the commands.

1. Open Windows Powershell and create the new directory.
```
mkdir c:/palbot; cd c:/palbot
```
2. Clone the repository and install the requirements.
```
git clone https://github.com/dkoz/palworld-palbot; cd palworld-palbot
python -m pip install setuptools
python -m pip install -r requirements.txt
```
3. Configure the env variables and server configuration.
```
copy .env.example .env
notepad .env
```
4. Start the bot
```
python main.py
```