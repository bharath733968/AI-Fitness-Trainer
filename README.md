# AI Fitness Trainer App

Build an AI-powered fitness trainer web application with the following features:

## Core Features
1. **Camera Monitoring**
   - Use the user’s webcam to track body movements in real time.
   - Apply pose detection (e.g., TensorFlow.js PoseNet / MediaPipe) to identify exercise postures like squats, push-ups, jumping jacks.
   - Count reps automatically when correct movements are detected.

2. **AI Feedback System**
   - For every rep, provide feedback:
     - If the posture is correct → say *“Good job, keep going!”*.
     - If the posture is incorrect → say *“Straighten your back”* or other posture corrections.
   - Feedback should be both on-screen (text overlay) and through **voice assistant** (speech synthesis).

3. **Countdown & Timer**
   - Before starting each exercise, add a **voice + visual countdown** (3…2…1…Go!).
   - Add workout timers (e.g., 30s sets, 10s rest) with progress bar.

4. **Voice Assistant**
   - Integrate text-to-speech (TTS) for real-time coaching.
   - Example: *“Start your squats now”*, *“5 reps completed”*, *“Workout finished, great job!”*.
   - Optionally add simple speech recognition to allow commands like *“Stop”*, *“Pause”*, *“Next exercise”*.

5. **User Interface**
   - Modern, clean fitness dashboard.
   - Webcam view in the center with exercise overlays (pose lines, rep count).
   - Left panel: Exercise instructions.
   - Right panel: Reps, sets, timer, and AI feedback.

6. **Technology Stack**
   - Frontend: React + TailwindCSS
   - AI Pose Tracking: TensorFlow.js (PoseNet) or MediaPipe
   - Voice: Web Speech API (speech synthesis + recognition)
   - State Management: React hooks or Zustand
   - Deployment: GitHub Pages or Vercel

## Expected Flow
1. User selects exercise type (Squats, Push-ups, etc.).
2. App activates webcam → starts pose tracking.
3. Voice assistant counts down: *“3, 2, 1, Go!”*.
4. User performs exercise:
   - AI monitors movements.
   - Counts reps.
   - Provides real-time feedback (both text & voice).
5. At the end → AI assistant gives summary: reps done, accuracy %, motivational message.

## Stretch Goals
- Add a **progress chart** over time (line graph of reps per day).
- Allow users to create custom workout plans.
- Multiplayer/Group training with AI monitoring for multiple people.
