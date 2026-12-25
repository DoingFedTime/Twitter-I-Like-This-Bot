# Twitter-I-Like-This-Bot
If you can copy and paste, you can use this. 

It's a snippet of javascript that auto likes for you, just drop it into your console! 
Use "NoLoop1-2Min.js" for the version that likes a post every 1-2 minutes. Both scripts keep running until you refresh the page or a pass finds no "Like" button; they differ only in the wait between likes (10 to 30 seconds in TwitterLikeBot.js, 1 to 2 minutes in NoLoop1-2Min.js). 

Add a ⭐ star ⭐ if this is useful to you, OR if you saved $50 per year because now you don't have to 
pay for a stupid FF or Chrome google extension.

# 🐦 Twitter I Like This Bot

<p align="center">
  <img src="https://media.tenor.com/RTDwD5D6G9EAAAAi/downsign-twitter-followers.gif" alt="Twitter I Like This Bot Logo"/>
</p>

## About 📚

This is a simple and fun JavaScript bot that automates 🤖 liking 🥰 Twitter posts, which (probably) helps with engagement, and gaining followers(?). 
It uses JavaScript (so no installing and no "git clone") to find and click the 'Like' button on Twitter posts at random intervals. 
This bot is intended to be used for educational purposes. 
<b> Please use it responsibly, and keep in mind that it might violate Twitter's Terms of Service. You agree to use this at your own risk. </b>
Each pass clicks the first "Like" button it finds on the page, then waits a random time and repeats until you refresh the page or a pass finds no "Like" button. Details below on customization.

## Features 🚀

- 🕓 Likes a tweet every 10 to 30 seconds (or any interval you set).
- 🕹️ Easy to start and stop. (Hit F12, open dev tools, paste the code in the console, hit enter; refresh the page to stop)
- 👀 Each pass clicks the first "Like" button on the page and keeps going until you refresh or no "Like" button is left.
- 💫 Simple, fun, (free) and educational!

## Customization 🎨

- **Editing the Time Between Likes** 

In the `autoLike` function, find the following line of code:

const randomInterval = getRandomInterval(10 * 1000, 30 * 1000);

Here, `10 * 1000` and `30 * 1000` represent the minimum and maximum wait times between likes, in milliseconds. To adjust these times, simply change the `10` and `30` to your desired number of seconds (in NoLoop1-2Min.js the line reads `getRandomInterval(60 * 1000, 120 * 1000)`).

- **Stopping the Script** 

Both scripts run until you refresh the page, or until a pass finds no "Like" button.

## Installation & Usage 🛠️

1. **Clone the repository**
OR just copy the code and paste it to your dev console! 

```bash
git clone https://github.com/DoingFedTime/Twitter-I-Like-This-Bot.git
```

2. **Open X (Twitter)** 
Navigate to [x.com](https://x.com/). `to stick to what you like search for a hashtag - this will make it so you like posts you actually like`

3. **Open the Developer Console**
Right-click anywhere, select 'Inspect', and then navigate to the 'Console' tab. `OR just hit F12`

4. **Paste and Run**
Copy the code from `TwitterLikeBot.js` OR `NoLoop1-2Min.js` in the repository, paste it into the console, and press 'Enter'. 

> ⚠️ **Warning:** This bot is intended for educational purposes. It might violate Twitter's Terms of Service, and could potentially lead to your account being suspended or banned. Use at your own risk.

## Contributing 🤝

We welcome contributions to improve this bot! Please feel free to submit a pull request or open an issue.

## License 📜

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.
