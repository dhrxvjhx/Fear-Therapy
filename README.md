<div align="center">

# 🧠 Fear Therapy VR

**Exposure therapy in virtual reality that reacts to your heart rate.**

![Unity](https://img.shields.io/badge/Unity_6-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![OpenXR](https://img.shields.io/badge/OpenXR-Meta_Quest-0467DF?style=flat-square&logo=meta&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-MAX30102-E7352C?style=flat-square&logo=espressif&logoColor=white)

</div>

Fear Therapy VR puts the user in controlled phobia scenarios and watches their pulse while they're inside. A MAX30102 sensor on an ESP32 streams BPM to a small server. If the heart rate spikes, the experience shows a calming prompt. If it crosses a danger threshold, it pulls the user out to a peaceful scene.

It was exhibited at **Twin Tech Expo**, where **130+ people** tried it.

## Scenarios

| Scene | Phobia | What happens |
|---|---|---|
| `Acro` | Acrophobia (heights) | A procedurally generated city. You teleport to progressively higher levels, with per-level spike alerts |
| `Nycto` | Nyctophobia (darkness) | A dark environment with flickering lights |
| `mazeeeeee` | Claustrophobia | A tight maze where doors close behind you as you move through it |
| `JapaneseGarden` | Calm space | Where the user is sent when their heart rate gets too high |
| `mainmenu` | — | Scenario selection in VR |

## How it works

```
MAX30102 ──► ESP32 ──POST /heartbeat──► heartbeat server ◄──GET /heartbeat── Unity (polls every 3–5 s)
                                                                       │
                              BPM ≥ spike threshold  → show calming UI for the current level
                              BPM ≥ danger threshold → load the peaceful scene
```

The server lives in **[dhrxvjhx/heartbeat-sensor](https://github.com/dhrxvjhx/heartbeat-sensor)**.

Key scripts:
- `HeartbeatManager` (in `FearTherapyVR.cs`): polls BPM, triggers spike alerts with a cooldown, and does the emergency scene switch
- `SceneLoader` (in `Assets/Scripts/SceneSelect.cs`): loads each scenario and moves the XR Origin to its spawn point
- `URPCityGenerator`: builds the city for the heights scenario
- `DoorManager`, `TeleportManager`, `SceneChangeTrigger`: maze doors, level teleporting, and scene transitions

## Running it

1. Open the project in **Unity 6000.0.42f1** with the URP and OpenXR packages from `Packages/manifest.json`.
2. Start the heartbeat server (`npm install && npm start` in `heartbeat-sensor`), then set its URL on the heartbeat manager in the scene.
3. Build to a Meta Quest, or press Play with the XR Device Simulator.

## Status

The original development machine was lost, so this repository holds the parts of the project that were recovered. Some scripts are earlier iterations with different BPM payload formats and scene names. The ESP32 firmware isn't included yet. Cleaning this up is on the list.

## Credits

Built by [Dhruv Jha](https://github.com/dhrxvjhx). Environment art comes from free Unity Asset Store packs; each keeps its own licence.
