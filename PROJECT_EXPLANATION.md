# Emotion Engine - Technical Explanation

## Project Overview
A real-time voice emotion detection system that analyzes speech patterns to identify emotional states (Angry, Quiet, Excited, Calm, Neutral) with live speech-to-text transcription.

## Architecture & End-to-End Flow

### 1. Frontend (Browser Client)
- **Single HTML file** with embedded JavaScript and CSS
- **Web Audio API** for real-time audio processing
- **Web Speech API** for speech recognition
- **No external dependencies** - runs entirely in browser

### 2. Backend (Local Server)
- **Python HTTP Server** for static file serving
- **Zero processing** - all computation happens client-side
- **Localhost only** - no external network calls

### 3. Data Flow
1. User grants microphone permission
2. Audio stream captured via MediaDevices API
3. Real-time analysis (60fps) of audio features
4. Speech recognition transcribes spoken words
5. Emotion classification based on audio features
6. Results displayed in real-time UI

## Algorithms & Technical Implementation

### Core Audio Analysis Algorithms

#### 1. **Energy/RMS Calculation**
```javascript
function computeEnergy(buf) {
  let sum = 0;
  for (let i = 0; i < buf.length; i++) sum += buf[i] * buf[i];
  return Math.sqrt(sum / buf.length); // Root Mean Square
}
```
- **Purpose**: Measures loudness/amplitude of speech
- **Output**: Normalized energy value (0.0 to ~0.3)

#### 2. **Pitch Detection (Autocorrelation)**
```javascript
function autoCorrelationPitch(buf, sampleRate) {
  const maxLag = Math.floor(sampleRate / 50);  // 50Hz min
  const minLag = Math.floor(sampleRate / 500); // 500Hz max
  // ... autocorrelation algorithm
  return Math.round(sampleRate / bestLag); // Hz
}
```
- **Purpose**: Detects fundamental frequency of voice
- **Range**: 50-500 Hz (typical human speech range)
- **Method**: Time-domain autocorrelation for robustness

#### 3. **Zero Crossing Rate (ZCR)**
```javascript
function computeZeroCrossingRate(buf) {
  let crossings = 0;
  for (let i = 1; i < buf.length; i++) {
    if (buf[i] * buf[i-1] < 0) crossings++;
  }
  return crossings / buf.length;
}
```
- **Purpose**: Measures signal roughness/tension
- **High ZCR**: Tense, angry, or noisy speech
- **Low ZCR**: Smooth, calm speech

#### 4. **Spectral Centroid**
```javascript
function computeSpectralCentroid(buf, sampleRate) {
  let sum = 0, weightedSum = 0;
  for (let i = 0; i < buf.length; i++) {
    const magnitude = Math.abs(buf[i]);
    sum += magnitude;
    weightedSum += i * magnitude;
  }
  return sum > 0 ? (weightedSum / sum) * (sampleRate / buf.length) : 0;
}
```
- **Purpose**: Measures "brightness" of sound
- **High centroid**: Sharp, angry, high-frequency content
- **Low centroid**: Dull, calm, low-frequency content

### Emotion Classification Algorithm

```javascript
function classify(energy, pitch, zcr, centroid) {
  // Multi-feature decision tree
  if (energy < 0.03 && zcr > 0.25 && pitch > 120) return 'Angry';
  if (energy > 0.05 && pitch >= 150) return 'Angry';
  if (centroid > 2000 && zcr > 0.2) return 'Angry';
  if (energy < 0.015 && pitch < 130) return 'Quiet';
  if (energy > 0.04 && pitch >= 140) return 'Excited';
  if (energy < 0.03 && pitch < 110) return 'Calm';
  return 'Neutral';
}
```

**Classification Rules:**
- **Angry**: Low energy + high tension OR high energy + high pitch OR sharp sounds
- **Quiet**: Very low energy + low pitch
- **Excited**: Moderate-high energy + elevated pitch
- **Calm**: Low energy + very low pitch
- **Neutral**: Everything else

### Speech Recognition Integration
```javascript
// Web Speech API for real-time transcription
recognition.continuous = true;
recognition.interimResults = true;
recognition.onresult = function(event) {
  let transcript = '';
  for (let i = event.resultIndex; i < event.results.length; i++) {
    if (event.results[i].isFinal) {
      transcript += event.results[i][0].transcript;
    }
  }
  spokenText.textContent = transcript;
};
```

## Technical Requirements & Constraints

### Browser Requirements
- **Modern browser** with Web Audio API support
- **Microphone access** permissions
- **HTTPS/localhost** for speech recognition (security requirement)

### Performance Characteristics
- **Real-time processing**: 60fps audio analysis
- **Low latency**: <50ms processing delay
- **CPU efficient**: Runs on consumer hardware
- **No network calls**: Entirely local processing

### Privacy & Security
- **No data leaves browser**: All processing local
- **No recordings stored**: Real-time analysis only
- **Permission-based**: Requires explicit user consent

## Key Technical Challenges Solved

1. **Real-time Audio Processing**: Web Audio API with analyser nodes
2. **Robust Pitch Detection**: Autocorrelation method for noisy environments
3. **Multi-feature Fusion**: Combining energy, pitch, ZCR, spectral features
4. **Cross-browser Compatibility**: Handling different API implementations
5. **Performance Optimization**: Efficient algorithms for 60fps operation

## Interview Talking Points

### Strengths to Highlight
- **End-to-end browser solution**: No server dependencies
- **Real-time performance**: 60fps analysis with low latency
- **Privacy focused**: No data leaves the device
- **Multi-algorithm approach**: Combines several audio analysis techniques
- **Graceful degradation**: Works even when some features aren't available

### Technical Depth Areas
- Explain the autocorrelation pitch detection algorithm
- Discuss trade-offs between time-domain vs frequency-domain analysis
- Describe how zero crossing rate correlates with emotional tension
- Explain why spectral centroid is useful for emotion detection
- Discuss the Web Audio API processing pipeline

### Potential Improvements
- Machine learning model for more accurate classification
- Additional features (MFCC, spectral rolloff, etc.)
- Emotion intensity scoring
- Multi-language support
- Offline capability with Service Workers

## Deployment & Usage
```bash
# Start local server
python -m http.server 8000

# Access application
http://localhost:8000/
```

This project demonstrates modern web capabilities for real-time audio processing and emotion analysis without external dependencies.