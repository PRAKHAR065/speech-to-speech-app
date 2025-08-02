# Speech-to-Speech AI Application

A Next.js application that provides offline-capable speech-to-speech translation using local Whisper WASM for transcription, OpenAI for LLM processing, and local TTS for synthesis.

## 🚀 Features

- **Offline-First Design**: Works offline except for OpenAI API calls
- **Local Speech Recognition**: Uses Whisper WASM for client-side transcription
- **AI-Powered Responses**: Integrates with OpenAI Chat Completion API
- **Local Text-to-Speech**: Synthesizes responses locally using TTS engine
- **Real-time Performance Metrics**: Tracks latency for STT, API, TTS, and playback
- **Progressive Web App**: Service Worker for caching and offline functionality
- **Modern UI**: Beautiful, responsive interface with dark mode support

## 🏗️ Architecture

### Core Components

1. **Web Workers**
   - `whisper-worker.js`: Handles Whisper WASM for local speech transcription
   - `tts-worker.js`: Manages local TTS synthesis

2. **Service Worker**
   - `sw.js`: Caches static assets and provides offline functionality
   - Preloads Whisper WASM and TTS model files

3. **API Routes**
   - `/api/chat`: OpenAI Chat Completion integration

4. **Main Application**
   - Real-time audio recording and processing
   - Performance monitoring and latency tracking
   - Conversation management

## 📋 Prerequisites

- Node.js 18+ 
- npm or yarn
- OpenAI API key
- Modern browser with WebAssembly support

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd speech-to-speech-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env.local` file in the root directory:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

4. **Download Whisper WASM files**
   Place the following files in the `public/whisper/` directory:
   - `whisper-tiny.en.wasm`
   - `whisper-tiny.en.bin`

5. **Download TTS model files**
   Place the following files in the `public/tts/` directory:
   - `model.json`
   - `vocab.json`

## 🚀 Running the Application

### Development Mode
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build
```bash
npm run build
npm start
```

## 🎯 Usage

1. **Initial Setup**: The app will automatically register a Service Worker and cache necessary assets
2. **Microphone Access**: Click the microphone button to start recording
3. **Speech Recognition**: Speak clearly into your microphone
4. **AI Processing**: Your speech is transcribed locally, sent to OpenAI, and processed
5. **Audio Response**: The AI response is synthesized locally and played back
6. **Performance Monitoring**: View real-time latency metrics for each step

## 📊 Performance Targets

- **Total Response Time**: < 1.2 seconds on good networks
- **STT Latency**: < 500ms for local Whisper processing
- **API Latency**: < 300ms for OpenAI requests
- **TTS Latency**: < 200ms for local synthesis
- **Playback Start**: < 100ms for audio playback

## 🔧 Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `OPENAI_API_KEY` | Your OpenAI API key | Yes |
| `NEXT_PUBLIC_APP_NAME` | Application name | No |
| `NEXT_PUBLIC_APP_DESCRIPTION` | Application description | No |

### Service Worker Configuration

The Service Worker caches the following assets:
- Static application files
- Whisper WASM files
- TTS model files
- API responses (when online)

## 🏗️ Project Structure

```
speech-to-speech-app/
├── public/
│   ├── sw.js                 # Service Worker
│   ├── whisper-worker.js     # Whisper WASM Worker
│   ├── tts-worker.js         # TTS Worker
│   ├── whisper/              # Whisper WASM files
│   ├── tts/                  # TTS model files
│   └── manifest.json         # PWA manifest
├── src/
│   └── app/
│       ├── api/
│       │   └── chat/
│       │       └── route.ts  # OpenAI API route
│       ├── page.tsx          # Main application
│       ├── layout.tsx        # Root layout
│       └── globals.css       # Global styles
├── package.json
└── README.md
```

## 🔍 Troubleshooting

### Common Issues

1. **Microphone Access Denied**
   - Ensure your browser has permission to access the microphone
   - Check browser settings for microphone permissions

2. **Whisper WASM Not Loading**
   - Verify Whisper WASM files are in `public/whisper/`
   - Check browser console for WebAssembly errors

3. **TTS Not Working**
   - Ensure TTS model files are in `public/tts/`
   - Check browser support for AudioContext

4. **OpenAI API Errors**
   - Verify your API key is correct
   - Check network connectivity
   - Ensure you have sufficient API credits

### Browser Compatibility

- **Chrome/Edge**: Full support
- **Firefox**: Full support
- **Safari**: Limited WebAssembly support
- **Mobile**: Limited due to WebAssembly restrictions

## 🚀 Deployment

### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Add environment variables in Vercel dashboard
3. Deploy automatically on push

### Other Platforms
- **Netlify**: Similar to Vercel deployment
- **AWS Amplify**: Configure build settings
- **Docker**: Use provided Dockerfile

## 📈 Performance Optimization

1. **Asset Preloading**: Service Worker caches critical files
2. **Web Workers**: Offload heavy processing to background threads
3. **Audio Optimization**: Efficient audio processing and playback
4. **Lazy Loading**: Load components and assets on demand

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- [Whisper.cpp](https://github.com/ggerganov/whisper.cpp) for WASM implementation
- [OpenAI](https://openai.com) for API access
- [Next.js](https://nextjs.org) for the framework
- [Tailwind CSS](https://tailwindcss.com) for styling
- [Lucide React](https://lucide.dev) for icons

## 📞 Support

For support and questions:
- Create an issue on GitHub
- Check the troubleshooting section
- Review browser compatibility notes
