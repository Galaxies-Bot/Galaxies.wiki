# Setup
The setup of how to use Galaxies' source code.
### Note: This repository might not have the full source, which you can check on [Galaxies' repl](https://repl.it/Irian3x3/Galaxies#index.js "Galaxies' repl!")

## Making your bot
> Unless you already know how to do this, skip this part.

How to make your bot
- Go to [Discord Dev Portal](https://discord.com/developers/applications)
- Click `New Application` and set a name, then click `Create`
- On the left you're gonna see a button that says `Bot`. Click that button and then click `Add Bot` and you will get a pop-up. Click `Yes, do it!`
- Next you copy your token  
#### **IMPORTANT: You should NOT share your token to ANYBODY**
## Cloning the repo
Open a powershell terminal and run this command:
```
$ git clone https://github.com/Galaxies-Bot/Galaxies.git
``` 
Install the required packages:
```
$ npm i discordbot-script
```
## Finishing the setup
Your token should **not** be inside your main js file. The token should be in the `.env` file, like this:
```
TOKEN=token
PREFIX=prefix
```
Replace `prefix` and `token` with your value.

## If you followed all of these steps correctly, you should have your ready bot! Just run in terminal `node .` to get it running!