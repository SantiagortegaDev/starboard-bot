# Starboard Bot
well, you know it's simple, when a message gets like 3 or 5 stars is reply in the starboard
(you can modify the amount of stars), algo modify the emoji and some advanced options, and the style of how the bot send the stars count

# /config-stars

![](screenshots/image1.png)

# /config-style

![](screenshots/image2.png)

# /help

![](screenshots/image3.png)

# /ping

![](screenshots/image4.png)

# Starboard example

![](screenshots/image5.png)

# IA?

yes, i use ia for the json code in python, to save all the configurations

# Try it

1. invite the bot to your server https://discord.com/oauth2/authorize?client_id=1563298807943532634

2. Config the bot with **/config-stars** and **/config-style**

3. Try it, react to a message (remember to check the configuration)

# Host it yourself


```
git clone https://github.com/SantiagortegaDev/starboard-bot.git
```

```
cd starboard-bot
```
sometimes you need to create a virtual enviroment to install the packages, so create it with
- ```
  python3 -m venv venv
  ```
- ```
  source venv/bin/activate
  ```
  
```
pip install -r requirements.txt
```

remember to place your discord token in the .env like the .env.example

```
nano .env
```
and write `ULTRASECRETDISCORDTOKEN=` and your token of course

```
python bot.py
```
