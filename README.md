# RepWise AI: Exercise Rep Counter and Posture Correction using MediaPipe, FastAPI and React

A computer vision project that watches you exercise and counts your reps. MediaPipe Pose tracks 33 body points from a webcam, a recorded video or a single photo, scores every rep from 0 to 100 and tells you in plain words what to fix in your posture.

![RepWise AI exercise rep counter and posture correction app on a laptop](https://project-api.codeaj.com/media/projects/images/repwise-ai-exercise-rep-counter-posture-correction-mediapipe-fastapi-re_8N5Jq8O.webp)

**Get the full source code:** [RepWise AI on CodeAj Marketplace](https://projects.codeaj.com/projects/repwise-ai-exercise-rep-counter-posture-correction-mediapipe-fastapi-react-final-year-project/)

> This repository is a project overview. The source code is not stored here. It's available from the listing linked above.

## What is RepWise AI?

Do three squats in front of a laptop and the counter goes up by three. RepWise AI turns pose estimation into something you can see working in a few seconds. It runs on a normal laptop CPU with no GPU, no paid API and no cloud account. The 5.7 MB pose model downloads once on first start, and after that the app works offline.

## Features

- **Live trainer:** webcam frames go to the FastAPI server about six times a second, and you see a skeleton over your body, a rep counter, the current stage and a live angle gauge.
- **Six exercises:** squat, push-up, bicep curl, lunge, shoulder press and a timed plank hold.
- **Form score per rep:** each rep is scored on how close it came to the ideal angle, minus points for every posture problem seen.
- **Posture tips:** chest dropping in a squat, hips sagging in a push-up, elbow drifting in a curl, torso leaning in a lunge.
- **Video analysis:** upload a set and get a rep table, an angle timeline chart and the key frame of each rep.
- **Photo form check:** one photo gives every joint angle, the movement phase and the fixes.
- **Dashboard and history:** weekly target, streak, charts, filters and a per-rep score view.
- **Coach view:** a coach login sees every athlete's reps, form trend and latest sessions.

## How it works

```
Webcam / video / photo
        |
  MediaPipe Pose (33 landmarks)
        |
  Joint angles (knee, elbow, hip, body line)
        |
  Rep state machine: rest -> work -> rest = 1 rep
        |
  Form score 0-100 + posture tips  ->  SQLite  ->  React dashboard
```

## Tech stack

| Part | Tools |
| --- | --- |
| Pose detection | MediaPipe Pose Landmarker (lite), OpenCV, NumPy |
| Backend | Python 3.10+, FastAPI, Uvicorn, Pydantic 2 |
| Database | SQLite3 |
| Front end | React 18, Vite 6, React Router 6, Chart.js 4, Lucide icons |
| Camera | WebRTC getUserMedia, HTML5 canvas |

## Who is it for?

- BCA, MCA, BTech CSE and BSc IT students looking for a computer vision final year project with a real UI
- Anyone learning FastAPI and React together (REST APIs, file uploads, token login, charts)
- Developers who want a base for a home workout or gym coaching app

Basic Python and some JavaScript are enough to follow the code.

## Get the full source code

The complete project is available on CodeAj Marketplace:

**[RepWise AI: Exercise Rep Counter and Posture Correction](https://projects.codeaj.com/projects/repwise-ai-exercise-rep-counter-posture-correction-mediapipe-fastapi-react-final-year-project/)**

The download has the FastAPI backend, the pose engine, the React front end, a seed script with demo users and workouts, sample exercise media and a setup guide. A setup and code walkthrough is offered as a separate paid service on the same page.

## About CodeAj Marketplace

[CodeAj Marketplace](https://projects.codeaj.com/) is a Bangalore-based store for final year and major project source code in Python, Django, Flask, FastAPI, Flutter, machine learning, computer vision, LLM, cyber security and more.
