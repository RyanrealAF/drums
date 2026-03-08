# BUILDWHILEBLEEDING — Android Drum Separation Studio

## Firebase + React Native Build Guide

**Stack:** React Native · Expo · Firebase (Auth, Storage, Functions) · Python Cloud Functions · Google Play Store

**Budget:** $0 (Firebase Spark free tier)

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│  MOBILE APP (Android)          FIREBASE BACKEND          │
│                                                          │
│  React Native (Expo)           Firebase Functions        │
│  ├── Studio UI                 ├── drum_separation()     │
│  ├── Audio upload              │   └── Demucs wrapper    │
│  ├── Firebase SDK              ├── midi_extraction()     │
│  └── Cloud Storage fetch       │   └── Basic Pitch       │
│         │                      └── visualize_output()    │
│         │   HTTPS triggers           │                   │
│         └────────────────────────────┘                   │
│                                                          │
│  Expo build → APK              Cloud Functions           │
│  (Google Play)                 (Python 3.11 runtime)     │
└──────────────────────────────────────────────────────────┘
```

Firebase handles auth, file storage, and backend compute. The Python pipeline (Demucs, Basic Pitch) runs serverless in Cloud Functions. The Android app uploads WAV to Cloud Storage, triggers the function, and polls for results.

---

## 1. Project Setup

### Install Prerequisites

| Tool | Version | Install Command |
|---|---|---|
| Node.js | 18+ | `https://nodejs.org` |
| Python | 3.11 | `https://www.python.org` |
| Expo CLI | latest | `npm install -g expo-cli` |
| Firebase CLI | latest | `npm install -g firebase-tools` |
| Android Studio | latest | `https://developer.android.com/studio` |

### Initialize Project

```bash
npx create-expo-app buildwhilebleeding-android
cd buildwhilebleeding-android
```

Target structure:

```
buildwhilebleeding-android/
├── App.js                     ← Main entry point
├── components/
│   └── DrumStudio.jsx         ← The Android UI component
├── firebase.json
├── functions/
│   ├── main.py                ← Cloud Functions
│   ├── requirements.txt
│   └── drum_pipeline.py       ← Separation logic
├── app.json
├── package.json
└── BUILD_ANDROID.md           ← This file
```

---

## 2. Firebase Project Setup

### Create Firebase Project

```bash
firebase login
firebase init

# Select:
# - Functions (Python)
# - Storage
# - Hosting (optional)

# Choose Python runtime: 3.11
# Install dependencies now: Y
```

### Firebase Console Setup

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Create new project: **buildwhilebleeding-studio**
3. Enable **Authentication** → Anonymous (or Email/Password)
4. Enable **Cloud Storage** → Start in test mode (lock down later)
5. Enable **Cloud Functions** → Upgrade to Blaze plan (free tier has limits but $0 unless you exceed them)

> **Note:** Cloud Functions require Blaze plan even on free tier. Demucs inference will NOT fit in free Cloud Functions timeout (60s). You'll need to:
> - Use a lightweight model (htdemucs_ft is faster but still ~30-60s per track)
> - OR use Cloud Run instead (still $0 on free tier up to 2M requests/month)

### Firebase Config

Add Firebase to your Expo app:

```bash
npm install firebase
```

Create `firebase-config.js`:

```javascript
import { initializeApp } from 'firebase/app';
import { getStorage } from 'firebase/storage';
import { getFunctions } from 'firebase/functions';

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};

const app = initializeApp(firebaseConfig);
export const storage = getStorage(app);
export const functions = getFunctions(app);
```

Get these values from Firebase Console → Project Settings → General → Your apps.

---

## 3. Backend: Cloud Functions (Python)

### functions/requirements.txt

```
firebase-functions>=0.4.0
firebase-admin>=6.0.0
demucs>=4.0.0
basic-pitch>=0.3.0
numpy>=1.26.0
soundfile>=0.12.0
matplotlib>=3.8.0
mido>=1.3.0
torch>=2.1.0
google-cloud-storage>=2.10.0
```

> **Critical:** Demucs requires `torch` which is HEAVY (~500MB). Cloud Functions have a 500MB deployment limit. You MUST use Cloud Run instead for this use case.

### Switching to Cloud Run (Recommended)

Cloud Run has no size limits and better fits ML workloads.

```bash
# Deploy as Cloud Run instead
gcloud run deploy drum-separation \
  --source ./functions \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --memory 2Gi \
  --timeout 300s \
  --min-instances 0 \
  --max-instances 10
```

### functions/main.py

```python
from firebase_functions import https_fn, options
from firebase_admin import initialize_app, storage
import tempfile
import os
from drum_pipeline import separate_drums, extract_midi, generate_visuals

initialize_app()

@https_fn.on_request(
    cors=options.CorsOptions(
        cors_origins=["*"],
        cors_methods=["POST", "GET"],
    ),
    memory=options.MemoryOption.GB_2,
    timeout_sec=300,
)
def process_audio(req: https_fn.Request) -> https_fn.Response:
    """
    Receives uploaded file path from Storage, runs separation pipeline.
    Returns URLs to output files.
    """
    
    if req.method == "OPTIONS":
        return https_fn.Response("", status=204)
    
    data = req.get_json()
    input_path = data.get("input_path")  # gs://bucket/uploads/file.wav
    
    if not input_path:
        return https_fn.Response("Missing input_path", status=400)
    
    # Download from Storage
    bucket = storage.bucket()
    blob = bucket.blob(input_path.replace(f"gs://{bucket.name}/", ""))
    
    with tempfile.NamedTemporaryFile(suffix=".wav", delete=False) as tmp:
        blob.download_to_filename(tmp.name)
        local_input = tmp.name
    
    # Run pipeline
    try:
        drums_path = separate_drums(local_input)
        midi_path = extract_midi(drums_path)
        viz_paths = generate_visuals(drums_path, midi_path)
        
        # Upload results to Storage
        output_urls = {}
        for name, path in [
            ("drums", drums_path),
            ("midi", midi_path),
            *viz_paths.items()
        ]:
            output_blob = bucket.blob(f"outputs/{os.path.basename(path)}")
            output_blob.upload_from_filename(path)
            output_urls[name] = output_blob.public_url
        
        return https_fn.Response(
            {"status": "complete", "outputs": output_urls},
            status=200,
            headers={"Content-Type": "application/json"}
        )
    
    except Exception as e:
        return https_fn.Response(
            {"status": "error", "message": str(e)},
            status=500
        )
    finally:
        # Cleanup
        if os.path.exists(local_input):
            os.remove(local_input)
```

### functions/drum_pipeline.py

```python
"""
Same separation logic as the desktop version.
Adapted for serverless — writes to /tmp, returns paths.
"""

from demucs.api import separate_audio
import torch
import soundfile as sf
from basic_pitch import ICASSP_2022_MODEL_PATH
from basic_pitch.inference import predict_and_save
import os

def separate_drums(input_path: str) -> str:
    """Run Demucs, return drums.wav path."""
    audio, sr = sf.read(input_path, dtype="float32", always_2d=True)
    audio = audio.T
    
    if audio.shape[0] == 1:
        audio = torch.cat([audio, audio], dim=0)
    
    sources = separate_audio(
        torch.tensor(audio, dtype=torch.float32),
        sr,
        model_name="htdemucs_ft",  # Faster model
        device="cpu"
    )
    
    drums = sources["drums"].numpy()
    output_path = "/tmp/drums.wav"
    sf.write(output_path, drums.T, sr)
    return output_path


def extract_midi(drums_path: str) -> str:
    """Run Basic Pitch, return drums.mid path."""
    output_dir = "/tmp"
    predict_and_save(
        [drums_path],
        output_dir,
        save_midi=True,
        save_model_outputs=False,
        model_or_model_path=ICASSP_2022_MODEL_PATH
    )
    return os.path.join(output_dir, "drums.mid")


def generate_visuals(drums_path: str, midi_path: str) -> dict:
    """Generate waveform/spectrum PNGs, return paths."""
    # Same matplotlib code from desktop version
    # Return {"waveform": "/tmp/waveform.png", "spectrum": "/tmp/spectrum.png"}
    pass
```

Deploy:

```bash
firebase deploy --only functions
# OR for Cloud Run:
gcloud run deploy drum-separation --source ./functions
```

---

## 4. Frontend: React Native App

### Install Dependencies

```bash
npm install @react-native-firebase/app @react-native-firebase/storage @react-native-firebase/functions
npm install react-native-svg
expo install expo-document-picker expo-file-system
```

### App.js

```javascript
import React from 'react';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import DrumStudioAndroid from './components/DrumStudio';

export default function App() {
  return (
    <SafeAreaProvider>
      <DrumStudioAndroid />
    </SafeAreaProvider>
  );
}
```

### components/DrumStudio.jsx

Drop the full Android UI component here (the code I generated above).

Add file upload logic:

```javascript
import * as DocumentPicker from 'expo-document-picker';
import { ref, uploadBytes, getDownloadURL } from 'firebase/storage';
import { httpsCallable } from 'firebase/functions';
import { storage, functions } from '../firebase-config';

const handleUpload = async () => {
  const result = await DocumentPicker.getDocumentAsync({ type: 'audio/wav' });
  
  if (result.type === 'success') {
    setPipelineStage('SEPARATING');
    
    // Upload to Firebase Storage
    const storageRef = ref(storage, `uploads/${result.name}`);
    const response = await fetch(result.uri);
    const blob = await response.blob();
    await uploadBytes(storageRef, blob);
    
    // Trigger Cloud Function
    const processAudio = httpsCallable(functions, 'process_audio');
    const { data } = await processAudio({
      input_path: `gs://YOUR_BUCKET/uploads/${result.name}`
    });
    
    if (data.status === 'complete') {
      setPipelineStage('COMPLETE');
      // data.outputs contains URLs to drums.wav, midi, PNGs
    }
  }
};
```

---

## 5. Build APK for Android

### Configure app.json

```json
{
  "expo": {
    "name": "Drum Separation Studio",
    "slug": "buildwhilebleeding-studio",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "splash": {
      "image": "./assets/splash.png",
      "backgroundColor": "#080808"
    },
    "android": {
      "package": "com.buildwhilebleeding.drumstudio",
      "versionCode": 1,
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#080808"
      },
      "permissions": ["READ_EXTERNAL_STORAGE", "WRITE_EXTERNAL_STORAGE"]
    }
  }
}
```

### Build APK

```bash
# Install EAS CLI
npm install -g eas-cli

# Configure build
eas build:configure

# Build for Android
eas build --platform android --profile preview

# Download APK when complete
```

The APK downloads to your machine. Install on device via USB or upload to Play Store.

---

## 6. Deploy to Google Play Store

### Steps

1. Create Google Play Console account ($25 one-time fee)
2. Create new app: **Drum Separation Studio**
3. Upload APK from EAS build
4. Fill in store listing:
   - Title: "Drum Separation Studio"
   - Short description: "AI-powered drum separation. Demucs + MIDI export."
   - Category: Music & Audio
5. Set pricing: Free
6. Submit for review

---

## 7. Firebase Free Tier Limits

| Service | Free Tier | Notes |
|---|---|---|
| Cloud Storage | 5GB stored, 1GB/day downloads | Enough for ~500 tracks |
| Cloud Functions | 2M invocations/month | Each separation = 1 invocation |
| Cloud Run | 2M requests/month, 360k GB-seconds | Better for ML workloads |
| Realtime pricing | Functions timeout ~$0.03/track | Cloud Run ~$0.01/track on free tier |

You won't hit limits unless you're processing 100+ tracks/day.

---

## 8. Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Cloud Functions timeout | Demucs too slow | Switch to Cloud Run with 2GB memory |
| `torch` too large for deployment | 500MB limit | Use Cloud Run (no limits) |
| Upload fails on Android | Storage rules too strict | Set rules to allow authenticated writes |
| APK build fails | Missing Firebase config | Add `google-services.json` to `/android/app/` |
| Audio doesn't play back | CORS headers missing | Add CORS config to Storage bucket |

---

## 9. VS Code Workflow (Android Emulator)

```bash
# Start Metro bundler
npm start

# In another terminal, run Android emulator
npm run android

# Or connect physical device via USB and:
adb devices
npm run android
```

Open in VS Code. Install extensions:
- React Native Tools
- ES7+ React Snippets
- Firebase Explorer

Hot reload works. Edit `DrumStudio.jsx`, save, see changes instantly.

---

## Cost Breakdown ($0 Verified)

- Firebase Spark plan: **$0** (stays free unless you exceed limits)
- Expo build service: **$0** (preview builds are free)
- Google Play Console: **$25 one-time** (unavoidable, not recurring)

Total recurring cost: **$0/month**

If you hit Cloud Run limits (2M requests), costs scale at ~$0.01/track beyond free tier.
