# # WhatsApp Spam Bot

## # Overview

This WhatsApp bot is built using whatsapp-web.js, Puppeteer, and LocalAuth to automate sending scheduled birthday messages (or any messages) to an individual or group on WhatsApp.

### It supports:

- ⏰ Time-based scheduled messaging
- 🔁 Automatic spam messages for a duration
- 💬 Manual commands (!test-now, !status, !schedule, !stop)
- 👥 Individual or Group messaging
- 🔐 Persistent login using LocalAuth
- 🖥 Full WhatsApp Web automation

## # Folder Structure

``` lua
whatsapp-bot/

│-- node_modules/
│-- index.js
│-- package.json
│-- package-lock.json
│-- .wwebjs_local_auth/

```

## # Installation Guide

- Install Node.js
- Create Project Folder

```
mkdir whatsapp-bot
cd whatsapp-bot
npm init -y
```

- Install Dependencies
```
npm install whatsapp-web.js qrcode-terminal puppeteer
```

- Add Your Code ---> Create index.js and paste the bot code.
- Run the Bot ---> `node index.js`



## # Authentication

- When running the bot:
  - It will show a QR code in the terminal
  - Scan it using:
- WhatsApp → Settings → Linked Devices → Link a Device
- Bot will authenticate and stay logged in automatically using LocalAuth.



## # Configuration

Inside the code, update the config object:

``` js
const config = {
    target: {
        name: 'Brother',
        number: '919876543210'  // Individual OR Group ID
    },
    schedule: {
        hour: 0,    // Midnight 12 AM
        minute: 0
    },
    spam: {
        message: 'Happy Birthday! 🎂🎉',
        durationMinutes: 5,
        intervalSeconds: 2
    }
};

```


## # Sending Message to a Group

### (1.) Get the Group ID :

- Inside any group, send : ----> `!id`
- Code will return :
``` sql
Group ID: 120363025340741234@g.us
```


### (2.) Set in config :
``` js
number: "120363025340741234@g.us"
```

### (3.) Ensure chatId uses :
``` js
const chatId = config.target.number;
```


> Group messaging now works.


## # Scheduling System

- The bot auto-calculates:
  - If scheduled time is yet to come today → run today
  - If scheduled time already passed → schedule for next day

#### Example :
``` js
hour: 0,
minute: 0
```

## # Spam Messaging Logic

Bot sends messages like:

``` python-repl
Happy Birthday! 🎂🎉 (1)
Happy Birthday! 🎂🎉 (2)
...
```

- Based On :
  - durationMinutes
  - intervalSeconds

#### Example :

``` java
5 minutes at 2 seconds interval = 150 messages approx.
```

## # Manual Commands

| Command     | Action                       |
| ----------- | ---------------------------- |
| `!test-now` | Immediate spam test          |
| `!status`   | Show bot schedule and status |
| `!schedule` | Show schedule in console     |
| `!id`       | Returns group ID             |
| `!stop`     | Stops the bot                |


## # Logs & Output

You will see:

``` yaml
🤖 Initializing WhatsApp Bot...
📱 QR Code scan karo:
🔐 Authenticated successfully!
⏰ Message scheduled for: 21/11/2025, 00:06
⏳ Time remaining: 18h 40m

```




## # Code

``` js
const { Client, LocalAuth } = require('whatsapp-web.js');
const qrcode = require('qrcode-terminal');

console.log('🤖 Initializing WhatsApp Bot...');

const client = new Client({
    authStrategy: new LocalAuth({
        clientId: "flexible-masti-bot"
    }),
    puppeteer: {
        headless: false, // QR code ke liye
        args: ['--no-sandbox', '--disable-setuid-sandbox']
    }
});

// **YAHAN TIME CHANGE KARO** - Easy Configuration
const config = {
    // Target Settings
    target: {
        name: 'Brother',
        number: '91----------' // Brother ka number 
    },
    
    // **TIME SCHEDULING** - Yahan time set karo
    schedule: {
        hour: 0,    // 0-23 (24 hour format) - **YAHAN CHANGE KARO**
        minute: 0, // 0-59 - **YAHAN CHANGE KARO**
        // Example: hour: 1, minute: 30 means 1:30 AM
        // Example: hour: 14, minute: 45 means 2:45 PM
    },
    
    // Message Settings
    spam: {
        message: 'Happy Birthday ---🎂🎉',
        durationMinutes: 5, // Kitne minutes tak spam
        intervalSeconds: 2  // Kitne seconds mein ek message
    }
};

// QR Code Event
client.on('qr', (qr) => {
    console.log('📱 QR Code scan karo:');
    qrcode.generate(qr, { small: true });
});

// Client Ready Event
client.on('ready', () => {
    console.log('✅ WhatsApp Client ready!');
    
    // Display current settings
    displayScheduleInfo();
    
    // Start time-based scheduling
    scheduleMessage();
    
    console.log('\n📝 Manual Commands:');
    console.log('   !test-now - Immediate test');
    console.log('   !status - Bot status');
    console.log('   !schedule - Show schedule info');
});

// Authentication
client.on('authenticated', () => {
    console.log('🔐 Authenticated successfully!');
});

client.on('auth_failure', (msg) => {
    console.error('❌ Auth failed:', msg);
});

// **FLEXIBLE SCHEDULING FUNCTION**
function scheduleMessage() {
    const now = new Date();
    const targetTime = new Date();
    
    // Set target time for today
    targetTime.setHours(config.schedule.hour, config.schedule.minute, 0, 0);
    
    // If time has passed today, schedule for tomorrow
    if (targetTime <= now) {
        targetTime.setDate(targetTime.getDate() + 1);
        console.log('⏰ Time passed today, scheduling for tomorrow');
    }
    
    const timeDiff = targetTime.getTime() - now.getTime();
    const hoursLeft = Math.floor(timeDiff / (1000 * 60 * 60));
    const minutesLeft = Math.floor((timeDiff % (1000 * 60 * 60)) / (1000 * 60));
    
    console.log(`\n⏰ Message scheduled for: ${formatTime(targetTime)}`);
    console.log(`⏳ Time remaining: ${hoursLeft}h ${minutesLeft}m`);
    
    // Schedule the message
    setTimeout(() => {
        console.log('🎉 SCHEDULED TIME REACHED!');
        startScheduledMasti();
    }, timeDiff);
}

// Display current schedule info
function displayScheduleInfo() {
    const scheduleTime = `${config.schedule.hour.toString().padStart(2, '0')}:${config.schedule.minute.toString().padStart(2, '0')}`;
    
    console.log('\n🎯 CURRENT SETTINGS:');
    console.log(`📱 Target: ${config.target.name} (${config.target.number})`);
    console.log(`⏰ Scheduled Time: ${scheduleTime}`);
    console.log(`💬 Message: "${config.spam.message}"`);
    console.log(`⏱️  Duration: ${config.spam.durationMinutes} minutes`);
    console.log(`🔄 Interval: Every ${config.spam.intervalSeconds} seconds`);
}

// Format time for display
function formatTime(date) {
    return date.toLocaleString('en-IN', {
        timeZone: 'Asia/Kolkata',
        year: 'numeric',
        month: '2-digit',
        day: '2-digit',
        hour: '2-digit',
        minute: '2-digit',
        hour12: false
    });
}

// Manual Commands
client.on('message', async (msg) => {
    const command = msg.body.toLowerCase().trim();
    
    if (command === '!test-now') {
        console.log('🚀 IMMEDIATE TEST STARTED!');
        await startBirthdaySpam();
        await msg.reply('🎉 Test started immediately!');
    }
    
    if (command === '!status') {
        const statusMsg = `🤖 Bot Status: Running\n⏰ Next message: ${config.schedule.hour}:${config.schedule.minute.toString().padStart(2, '0')}\n📱 Target: ${config.target.name}`;
        await msg.reply(statusMsg);
    }
    
    if (command === '!schedule') {
        displayScheduleInfo();
        await msg.reply('📋 Schedule info displayed in console');
    }
    
    if (command === '!stop') {
        await msg.reply('🛑 Bot stopping...');
        process.exit(0);
    }
});

// **MAIN SPAM FUNCTION**  
async function startScheduledMasti() {
    console.log('🎊 Starting Scheduled Masti!');
    
    // Send initial notification
    try {
        const chatId = config.target.number + '@c.us';
        const initialMsg = `🤖 SCHEDULED MESSAGE ACTIVATED!\nTime: ${new Date().toLocaleTimeString()}\nSpam starting in 3 seconds...`;
        await client.sendMessage(chatId, initialMsg);
        console.log('📱 Initial notification sent!');
    } catch (error) {
        console.error('❌ Error sending initial message:', error);
    }
    
    // Start spam after 3 seconds
    setTimeout(() => {
        startBirthdaySpam();
    }, 3000);
}

// Birthday Spam Function
async function startBirthdaySpam() {
    const chatId = config.target.number + '@c.us';
    const endTime = Date.now() + (config.spam.durationMinutes * 60 * 1000);
    let messageCount = 0;
    
    console.log(`🔥 Starting ${config.spam.durationMinutes}-minute spam...`);
    
    const spamInterval = setInterval(async () => {
        if (Date.now() >= endTime) {
            clearInterval(spamInterval);
            console.log(`✅ Spam completed! Total messages: ${messageCount}`);
            
            // Send completion message
            try {
                await client.sendMessage(chatId, `✅ Masti complete!\nMessages sent: ${messageCount}\nTime: ${new Date().toLocaleTimeString()}`);
            } catch (error) {
                console.error('❌ Error sending completion message');
            }
            return;
        }
        
        try {
            const message = `${config.spam.message} (${messageCount + 1})`;
            await client.sendMessage(chatId, message);
            messageCount++;
            console.log(`📱 Message ${messageCount}: Sent successfully`);
        } catch (error) {
            console.error(`❌ Message ${messageCount + 1} failed:`, error.message);
        }
    }, config.spam.intervalSeconds * 1000);
}

// Initialize
console.log('🚀 Starting flexible WhatsApp bot...');
console.log(`🕐 Current time: ${new Date().toLocaleTimeString()}`);

client.initialize().catch(err => {
    console.error('❌ Initialization failed:', err);
});



```
