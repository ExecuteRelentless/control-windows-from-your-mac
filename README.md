# I run my Windows laptop from my Mac without touching it. Teams calls, webcam, email, files. Here's the exact setup.


![cover](images/cover.png)

I have a Windows laptop that I use only for my other work. I keep it that way on purpose. Nothing else goes on it. No extra apps, nothing personal.

The problem is I live on my Mac. 2 desks, 2 keyboards, 2 mice, a second pair of headphones for calls. It got old fast.

So I found a way to run the whole laptop from my Mac. I join Teams calls on it, answer Teams messages and reply to emails, all from a browser tab on my Mac. The laptop's sound comes out of my Mac. My Mac's mic and webcam show up on the laptop as if they were plugged into it. And a file I save on one shows up on the other a few seconds later.

The laptop has no idea a Mac is involved. As far as it knows, it has a monitor, a keyboard, a mouse, a mic and a webcam plugged in.

It all runs through a small box called a PiKVM, plus Tailscale so I can reach it safely from anywhere. Claude did most of the setup for me from the Terminal. Here's the whole thing, step by step.

## What you need

- A PiKVM V4 Plus (about $330 to $400 USD, depending on the shop)
- An HDMI cable (it's not in the box)
- A free Tailscale account
- Syncthing on both computers (also free)
- A Claude plan with Claude Code, if you want Claude to do the setup like I did

Everything else comes in the box: the power supply, an Ethernet cable and a USB cable.

![how the pieces connect](images/diagram.png)

## Step 1: Buy the PiKVM V4 Plus

Go to pikvm.org and click Buy. The page lists every shop that sells it, with stock and price. I went with the V4 Plus.

![PiKVM buy page](images/1-buy.png)

## Step 2: Plug it in

4 cables, and each only fits in 1 spot:

1. HDMI from the laptop into the PiKVM's HDMI port. This is how the PiKVM sees the screen (and hears the sound).
2. The USB cable from the PiKVM's OTG port into a USB port on the laptop. This is how it types and clicks.
3. Ethernet from the PiKVM to your router.
4. The 12V power supply.

Give it a few minutes the first time and don't unplug it while it boots. When it's ready, the little screen on the front shows its address.

The laptop just sees a new keyboard, mouse and display. You don't install anything on it for this part.

## Step 3: Let Claude do the first setup

Out of the box the PiKVM has 2 default passwords: admin/admin for the web page and root/root for the system underneath. Change both before you do anything else.

You can do this by hand, but I had Claude do it from the Terminal. If you've never used Claude Code, it's a 1 line install (I walked through it in [my Mac apps guide](https://github.com/ExecuteRelentless/build-mac-apps-with-claude)). Start Claude and paste this:

> My new PiKVM V4 Plus is plugged into my router. Find it on my network and SSH in as root (the default password is root). Then change the root password and the web interface password (stop and let me type the new ones myself), and run pikvm-update. The PiKVM is read-only by default, so run rw before any change and ro after. Ask me before you reboot it.

![first setup prompt](images/2-prompt-first-setup.png)

The PiKVM's system is read-only by default. If you change something without switching it to read-write first, it either fails or quietly disappears on the next reboot. Telling Claude up front saved me a lot of head scratching.

## Step 4: Put it on Tailscale (the safe way in)

You never want a PiKVM's login page open to the internet. Whoever gets in controls the computer behind it.

Tailscale makes a private network out of your own devices. My Mac and the PiKVM can reach each other from anywhere, and nobody else can see either of them. No router settings, no open ports.

1. Make a free account at tailscale.com and install the Tailscale app on your Mac.
2. Paste this to Claude:

> Install Tailscale on the PiKVM the way docs.pikvm.org/tailscale says, start it, and give me the login link so I can add it to my Tailscale account. Once it shows up, set up an SSH key from this Mac, turn off password logins, and make the web interface listen only on the Tailscale address. Test that everything still works over Tailscale before you lock anything down.

![Tailscale prompt](images/3-prompt-tailscale.png)

Claude installs it and hands you a link. Open it, approve the PiKVM, and it shows up in your Tailscale list next to your Mac.

Then open the Tailscale admin page and turn off key expiry for the PiKVM (the PiKVM docs recommend this too). Otherwise it drops off your network when the key runs out, and you'd have to be in the same room as it to fix that.

One day my internet provider gave the PiKVM a new address after a reboot, and for part of a day its login page could be reached from the open internet. That's why it now only listens on its Tailscale address. It doesn't matter what my provider does anymore.

## Step 5: Open the laptop in your browser

On your Mac, open a browser and go to https:// followed by the PiKVM's Tailscale address (the Tailscale app shows it, it starts with 100). The browser warns about the certificate the first time. That's normal for a box on your own network. Log in with your new web password.

The laptop's screen fills the tab. Click into it and your Mac's keyboard and mouse now drive the laptop.

![PiKVM web interface](images/4-webui.png)

A couple of things I'd know on day 1:

- Your Mac grabs some key combos for itself (like Cmd+Tab). The Shortcuts menu at the top sends them to the laptop instead, including Ctrl+Alt+Del.
- Put the browser in full screen. It feels a lot more like sitting at the laptop.

## Step 6: Sound, mic and webcam through your Mac

On the V4 Plus, sound from the laptop to your Mac works out of the box. The mic and webcam need to be switched on first. Paste this to Claude:

> Turn on the microphone and webcam passthrough on the PiKVM. Follow docs.pikvm.org/audio and docs.pikvm.org/camera. Back up every file before you change it, check that override.yaml is still valid before you save it, then reboot and confirm both are working.

![mic and camera prompt](images/6-prompt-mic-camera.png)

After the reboot, open the web page and click System at the top right. Then:

1. Video mode: WebRTC H.264
2. Multimedia: on (this turns sound, mic and camera on or off together)
3. Audio volume: above 0 (at 0 you hear nothing)
4. Microphone: on, then pick your Mac's mic
5. Camera: on, then pick your Mac's camera

Your browser asks to use the mic and camera. Allow both.

![PiKVM System menu](images/5-system-menu.png)

Now on the laptop, open Teams settings, then Devices, and set the speaker, mic and camera to the PiKVM.

At first Windows sounds came through fine, but Teams calls were silent. Teams was still sending sound to the laptop's own speakers. Setting Teams (and the Windows default communications device) to the PiKVM fixed it.

The webcam tops out at 1280x720 for now, which is fine for calls. I'd also wear headphones on the Mac, so your mic doesn't pick up the call coming out of your speakers.

## Step 7: Join meetings

Now a Teams call goes like this: open the PiKVM tab, click Join on the laptop, talk. People hear me through my Mac's mic and see me through my Mac's camera. And since it's all over Tailscale, I can do it from anywhere with internet.

If the mouse ever feels slow, check your own connection before you blame the PiKVM. Mine lagged badly once. The cause turned out to be a VPN on my travel router, not the box.

## Step 8: Files both ways with Syncthing

For files I use Syncthing. It keeps 1 folder the same on both computers. I save a file into the Sync folder on the laptop and a few seconds later it's on my Mac, and the other way around too.

> Install Syncthing on this Mac with Homebrew and start it. Then walk me through setting it up on my Windows laptop and pairing the 2, so a folder called Sync stays the same on both.

![Syncthing prompt](images/7-prompt-syncthing.png)

You'll need to do a few clicks on the laptop for this one (through the PiKVM tab, of course). Once the 2 are paired, they show each other as Up to Date.

![Syncthing paired](images/8-syncthing.png)

When the laptop connects to a VPN, Syncthing can drop for a few minutes. It usually comes back on its own. If it stays stuck, restarting Syncthing on the laptop brings it back.

## Step 9: Drive it from the Terminal

The PiKVM has a built-in API, so a small script on my Mac can take a screenshot of the laptop screen, move the mouse, click and type. And Claude can use that script. It looks at the screenshot, works out where to click and does it.

> Write me a small script called kvm.sh that uses the PiKVM API over Tailscale. It should take a screenshot of the laptop screen, click at a spot, scroll and type text. Then take a screenshot and tell me what's on the laptop screen right now.

![kvm.sh prompt](images/9-prompt-kvm-script.png)

I use it for the boring stuff on the laptop: opening apps, moving files into the Sync folder, clicking through settings. 2 lessons from doing this a lot:

- Take a fresh screenshot right before any typing. Once a pop-up came up between the screenshot and the typing, and the text went into the wrong window.
- Send key combos as 1 shortcut, not as separate key presses. Each press is its own trip over the network, so a key can stay "held" long enough to repeat. I once pasted the same text 5 times that way.

## My security checklist

- Change both default passwords (Step 3).
- Only reach the PiKVM over Tailscale. Never open ports on your router for it.
- Lock the web page and SSH to the Tailscale address.
- SSH with a key, and turn password logins off.
- Turn off key expiry for the PiKVM only, not for every device.
- Keep it updated with pikvm-update.

## What it costs

The PiKVM (about $385 from the US shop) and an HDMI cable. Tailscale and Syncthing are free for personal use, and I already pay for Claude.

Once it's set up, the laptop just sits there, and I do all of that work from my Mac.
