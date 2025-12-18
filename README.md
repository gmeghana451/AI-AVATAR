# 🤖 Real-Time AI Avatar Project

A fully functional real-time AI avatar using HeyGen Live Avatar API that responds dynamically to user input.

## ✨ Features

- ✅ **Real-time Avatar** - Not pre-recorded, generates responses on the spot
- ✅ **Live Speech** - Avatar speaks with lip-sync in real-time
- ✅ **Text Input** - Type messages to interact
- ✅ **Voice Input** - Use microphone for voice commands (Chrome/Edge)
- ✅ **AI Responses** - Dynamic AI-generated responses (OpenAI GPT integration)
- ✅ **WebRTC Streaming** - Live video streaming via WebRTC

## 🚀 Quick Start Guide

### Step 1: Get API Keys

#### HeyGen API Key (Required)
1. Go to [HeyGen](https://www.heygen.com/)
2. Sign up for a free account
3. Navigate to Settings → API Keys
4. Create a new API key
5. Copy the key

#### OpenAI API Key (Optional - for better AI responses)
1. Go to [OpenAI Platform](https://platform.openai.com/)
2. Sign up and add payment method ($5 minimum)
3. Go to API Keys section
4. Create new secret key
5. Copy the key

### Step 2: Install Dependencies

```bash
# Open terminal in the project folder
npm install
```

### Step 3: Configure Environment

1. Copy `.env.example` to `.env`:
```bash
copy .env.example .env
```

2. Open `.env` and add your API keys:
```env
HEYGEN_API_KEY=your_heygen_api_key_here
OPENAI_API_KEY=your_openai_api_key_here
PORT=3000
```

### Step 4: Run the Project

```bash
npm start
```

Open your browser and go to: **http://localhost:3000**

## 📱 How to Use

1. **Start Avatar** - Click "Start Avatar" button
2. **Wait for Connection** - Avatar will initialize (10-15 seconds)
3. **Chat** - Type your message or click microphone icon
4. **Watch** - Avatar responds with voice and lip-sync in real-time
5. **Stop** - Click "Stop Avatar" when done

## 🌐 Deployment Options (Free Hosting)

### Option 1: Render.com (Recommended)
1. Create account on [Render.com](https://render.com/)
2. Click "New +" → "Web Service"
3. Connect your GitHub repository
4. Set Environment Variables (add your API keys)
5. Deploy!

### Option 2: Railway.app
1. Sign up at [Railway.app](https://railway.app/)
2. Click "New Project" → "Deploy from GitHub"
3. Select your repository
4. Add environment variables
5. Deploy

### Option 3: Cyclic.sh
1. Go to [Cyclic.sh](https://cyclic.sh/)
2. Connect GitHub account
3. Select repository
4. Add environment variables
5. Deploy

## 📁 Project Structure

```
frontend/
├── public/
│   ├── index.html      # Main HTML file
│   ├── styles.css      # Styling
│   └── app.js          # Frontend JavaScript
├── server.js           # Backend Express server
├── package.json        # Dependencies
├── .env.example        # Environment variables template
└── README.md           # This file
```

## 🛠️ Technologies Used

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js, Express.js
- **APIs**: HeyGen Live Avatar API, OpenAI GPT API
- **Streaming**: WebRTC for real-time video
- **Voice**: Web Speech API for microphone input

## 📝 API Endpoints

- `POST /api/heygen/create-session` - Create new avatar session
- `POST /api/heygen/start-session` - Start WebRTC connection
- `POST /api/heygen/speak` - Make avatar speak text
- `POST /api/heygen/stop-session` - Stop avatar session
- `POST /api/chat` - Generate AI response

## 🎨 Customization

### Change Avatar
In `server.js`, modify the avatar name:
```javascript
avatar_name: 'Angela-inblackskirt-20220820'
// Other options: 'Josh-incasualsuit-20230714', 'Anna-inwhiteskirt-20230816'
```

### Change Voice
Modify the voice_id:
```javascript
voice_id: 'en-US-JennyNeural'
// Other options: 'en-US-GuyNeural', 'en-GB-SoniaNeural'
```

## ⚠️ Common Issues

### Issue: "Failed to create session"
- **Solution**: Check if HEYGEN_API_KEY is set correctly in `.env`

### Issue: "Connection timeout"
- **Solution**: Check internet connection, firewall, or try different browser

### Issue: "Voice input not working"
- **Solution**: Use Chrome/Edge browser, allow microphone permissions

### Issue: Avatar not visible
- **Solution**: Wait 15-20 seconds for connection, check browser console

## 💡 Tips for Demo

1. Test microphone before demo
2. Use good internet connection
3. Keep messages concise (2-3 sentences)
4. Pause between messages
5. Have backup questions ready

## 📊 Free Tier Limits

- **HeyGen**: Limited free credits (check their pricing)
- **OpenAI**: Pay-as-you-go ($0.002 per 1K tokens)
- **Hosting**: Usually 750 hours/month free

## 🔗 Useful Links

- [HeyGen API Docs](https://docs.heygen.com/)
- [OpenAI API Docs](https://platform.openai.com/docs)
- [WebRTC Guide](https://webrtc.org/)

## 📧 Support

For issues or questions, check:
1. Browser console for errors
2. Server logs in terminal
3. HeyGen API status
4. Network connection

## 🎯 Next Steps

- [ ] Add more avatars
- [ ] Add conversation history
- [ ] Add file upload support
- [ ] Add emotion detection
- [ ] Add language selection

---

**Made with ❤️ for AI Avatar Intern Task**
