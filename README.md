# video_call_system



<img width="1052" height="405" alt="image" src="https://github.com/user-attachments/assets/04ee97f2-89bf-4c00-9c44-f81f4acc8310" />
         User A                          User B
    +----------------+              +----------------+
    | Camera + Mic   |              | Camera + Mic   |
    +-------+--------+              +--------+-------+
            |                                |
            |                                |
            +-------- WebRTC Connection ------+
                     (Audio + Video)

                    ↑              ↓
              WebSocket Server (Signaling)
                 Django / Node.js



                 Ye bahut accha question hai. Agar tum WebSocket samajh gaye ho, to **Video Call System** samajhna uska next step hai.

Sabse pehle ek important baat:

> **WebSocket video ko directly transfer nahi karta.**
> Video aur audio ka real transfer **WebRTC** karta hai.
> WebSocket sirf dono users ko connect karwane (signaling) ke liye use hota hai.

---

# Video Call Architecture

```text
         User A                          User B
    +----------------+              +----------------+
    | Camera + Mic   |              | Camera + Mic   |
    +-------+--------+              +--------+-------+
            |                                |
            |                                |
            +-------- WebRTC Connection ------+
                     (Audio + Video)

                    ↑              ↓
              WebSocket Server (Signaling)
                 Django / Node.js
```

Yani:

* 📹 Video → WebRTC
* 🎤 Audio → WebRTC
* 🤝 Connection setup → WebSocket

---

# Real Example (WhatsApp Call)

Maan lo tum Rahul ko call karte ho.

### Step 1

Tum "Call" button dabate ho.

React

```text
Call Rahul
```

---

### Step 2

React WebSocket se server ko message bhejta hai.

```json
{
  "type":"call",
  "to":"Rahul"
}
```

Server Rahul ko message bhej deta hai.

```text
Rahul
Incoming Call...
```

Abhi tak video start nahi hua.

---

### Step 3

Rahul Accept karta hai.

Rahul

```text
Accept
```

WebSocket

```json
{
 "type":"accept"
}
```

---

### Step 4

Ab WebRTC start hota hai.

Browser permission mangta hai.

```javascript
navigator.mediaDevices.getUserMedia({
 video:true,
 audio:true
})
```

Browser Camera aur Mic open kar deta hai.

---

### Step 5

Ab Browser ek **Offer** banata hai.

```text
Offer
```

Offer me likha hota hai:

> Main VP8 codec use karunga.

> Audio Opus me bhejunga.

> Resolution 720p.

Ye Offer WebSocket ke through doosre user ko bheja jata hai.

---

### Step 6

Doosra user **Answer** bhejta hai.

```text
Answer
```

Offer aur Answer exchange hone ke baad dono browsers ek doosre ko samajh lete hain.

---

### Step 7

Ab ICE Candidate exchange hote hain.

Ye batata hai:

> Main kis IP aur Port se available hoon.

Ye bhi WebSocket se bheja jata hai.

---

### Step 8

Connection ban jata hai.

```text
User A  <-----------------------> User B

Audio

Video

Screen Share

Chat
```

Ab video direct browser se browser jata hai.

Server ke through nahi.

---

# Simple Flow

```text
Call Button

↓

WebSocket

↓

Offer

↓

Answer

↓

ICE Candidate

↓

WebRTC Connected

↓

Video Start
```

---

# Technologies

| Kaam        | Technology        |
| ----------- | ----------------- |
| Frontend    | React             |
| Backend     | Django / Node.js  |
| Signaling   | WebSocket         |
| Video       | WebRTC            |
| Camera      | getUserMedia()    |
| Live Stream | RTCPeerConnection |
| STUN        | NAT traversal     |
| TURN        | Relay server      |

---

# STUN Server kya hota hai?

Har computer ka public IP easily nahi milta.

Browser Google ke free STUN server se puchta hai.

```text
stun.l.google.com
```

Browser bolta hai

> Mera Public IP kya hai?

STUN bata deta hai.

---

# TURN Server kya hota hai?

Kabhi firewall ya NAT ki wajah se direct connection nahi banta.

Tab TURN server use hota hai.

```text
A

↓

TURN

↓

B
```

TURN video ko relay karta hai.

---

# React me Camera kaise open hota hai?

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: true,
  audio: true,
});

videoRef.current.srcObject = stream;
```

Ye tumhari camera feed screen par dikhata hai.

---

# Peer Connection

```javascript
const peer = new RTCPeerConnection({
  iceServers: [
    {
      urls: "stun:stun.l.google.com:19302",
    },
  ],
});
```

Ye WebRTC connection create karta hai.

---

# Video Send

```javascript
stream.getTracks().forEach(track => {
    peer.addTrack(track, stream);
});
```

Ye camera aur mic ke tracks bhejta hai.

---

# Django ka Role

Django video ko stream nahi karta.

Django sirf:

* Login
* Authentication
* Call Request
* Online Users
* Chat History
* Signaling (WebSocket)

handle karta hai.

---

# Agar 2 log baat kar rahe hain

```text
React A

↓

WebSocket

↓

Django Channels

↓

React B
```

Sirf signaling.

Video direct:

```text
React A

⇄

React B
```

---

# Agar Group Call ho

Agar 10 log ek call me hain, to har browser ko sabse connect karna bahut heavy ho jata hai.

Tab SFU (Selective Forwarding Unit) use hota hai, jaise:

* Janus
* Jitsi
* LiveKit
* mediasoup

Architecture:

```text
      User A
          \
           \
      User B ----> SFU ----> User C
           /
          /
      User D
```

---

# Tumhare liye Learning Roadmap

Agar tum React + Django developer ho, to is order me seekho:

1. HTTP Basics
2. WebSocket (Done)
3. JavaScript Async Programming
4. Media APIs (`getUserMedia`)
5. WebRTC Basics
6. SDP Offer & Answer
7. ICE Candidates
8. STUN & TURN
9. Django Channels (Signaling Server)
10. React Video Call UI
11. Screen Sharing
12. Recording
13. Group Video Calls (SFU)

## Beginner Project Plan

1. 🎥 Camera preview (sirf apna video dikhana)
2. 🎤 Mic on/off
3. 👥 1-to-1 video call using React + Django + WebSocket + WebRTC
4. 💬 Call ke saath chat
5. 📺 Screen sharing
6. 👨‍👩‍👧 Multi-user video room

Is sequence me chaloge to concepts step-by-step clear hote jayenge aur tum end me Zoom ya Google Meet jaisa basic video call application bana paoge.




Final Project

Hum ye project banayenge:

Django Video Call System

Features:

✅ User Registration
✅ Login/Logout
✅ User Dashboard
✅ Online Users
✅ Call Button
✅ Incoming Call Popup
✅ Accept/Reject
✅ Video Calling
✅ Audio Calling
✅ Chat
✅ Camera On/Off
✅ Mic Mute/Unmute
✅ Screen Share
✅ End Call
✅ Call History
✅ Responsive UI

Technology:

HTML
CSS
JavaScript
Django
Django Channels
WebSocket
WebRTC
SQLite (baad me PostgreSQL bhi kar sakte hain)
Hum is project ko 25–30 modules me banayenge
Module 1

Project Setup

Module 2

Django Authentication

Module 3

Dashboard

Module 4

Online Users

Module 5

WebSocket

Module 6

Chat

Module 7

Camera Access

Module 8

Microphone Access

Module 9

Video Preview

Module 10

Call Request

Module 11

Accept Call

Module 12

Reject Call

Module 13

WebRTC

Module 14

Offer

Module 15

Answer

Module 16

ICE Candidate

Module 17

Live Video

Module 18

Mic Button

Module 19

Camera Button

Module 20

Screen Share

Module 21

End Call

Module 22

Call History

Module 23

Deployment

Module 24

HTTPS

Module 25

Production

Project Structure
VideoCallProject/

│

├── manage.py

├── videocall/

│      settings.py

│      urls.py

│      asgi.py

│      routing.py

│

├── accounts/

│      models.py

│      views.py

│      urls.py

│

├── call/

│      consumers.py

│      routing.py

│      models.py

│

├── templates/

│      login.html

│      register.html

│      dashboard.html

│      call.html

│

├── static/

│      css/

│      js/

│          call.js

│          dashboard.js

│

└── db.sqlite3
Project ka Flow
Register

↓

Login

↓

Dashboard

↓

Online Users

↓

Call Button

↓

WebSocket

↓

Incoming Call

↓

Accept

↓

WebRTC

↓

Video Started

↓

End Call
Ye course kaise chalega?

Har module me main 4 cheezein dunga:

Concept – Ye feature kya hai aur kyun chahiye.
Diagram – Flow aur architecture.
Code – Step-by-step implementation.
Explanation – Har line ka meaning.

Aur har module ke end me:

Mini assignment
Interview questions
Common errors aur unke solutions

Is tarah tum sirf copy-paste nahi karoge, balki samjhoge bhi.

Ek important baat

Video call banana sirf Django seekhne ka topic nahi hai. Isme ye sab technologies milkar kaam karti hain:

Django (Backend)
HTML/CSS/JS (Frontend)
WebSocket (Signaling)
WebRTC (Audio/Video)
Browser Media APIs
Networking (ICE, STUN, TURN)

Isliye ise step-by-step banana hi best approach hai.

Main tumhare saath poora project banaunga

Main har module me:

Folder create karwaunga
Har file likhwaunga
Har code line explain karunga
Errors fix karwaunga
End me deployment bhi sikhaunga

Aur jab project complete hoga, tumhare paas:

📂 Complete source code
📖 Detailed notes
💼 Resume project
🎤 Interview preparation
