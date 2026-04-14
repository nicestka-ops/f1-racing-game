# F1 Racing Game Prototype

High-graphics F1 racing game prototype project skeleton for Unity.

## Structure
- Assets/
  - Scripts/
    - CarController.cs
    - CarPhysics.cs
    - VehicleDynamics.cs
    - PlayerInput.cs
    - WheelSuspension.cs
    - RaceManager.cs
    - RaceHUD.cs
    - RaceUI.cs
    - TrackManager.cs
    - AIDriver.cs
    - CameraController.cs
    - GameManager.cs
    - FinishLineTrigger.cs
    - VehicleAudio.cs
    - HDRPSetup.cs
    - TireEffects.cs
    - VehicleTuning.cs
    - AssetManager.cs
    - TuningUI.cs
- Packages/
- ProjectSettings/

## Progress
- Project skeleton created
- Basic car controller implemented
- High-precision physics and AI driver scripts added
- Player input and vehicle dynamics systems added
- Wheel suspension system and anti-roll control added
- Race lap manager and HUD added
- Race UI added for cockpit information
- Track manager and AI pathing improved
- Game manager created for race reset and initialization
- Finish line detection and race completion trigger added
- Vehicle engine audio system added
- HDRP high-end graphics setup added
- Tire skid effects and visual feedback added
- Vehicle tuning system with aerodynamic and suspension adjustments added
- Asset manager for organizing models, audio, and effects added
- Tuning UI for real-time parameter adjustment added
- Camera follow system added

## Asset Recommendations
For high-quality visuals, import the following from Unity Asset Store:
- **Cars**: "Low Poly Cars Pack" or "Realistic Car Pack" for F1-style vehicles
- **Tracks**: "Racing Track Pack" or "Circuit Tracks" for realistic circuits
- **Audio**: "Vehicle Sound Pack" for engine and tire sounds
- **Effects**: "Particle Effects Pack" for skid marks and exhaust
- **HDRP Assets**: "HDRP Materials Pack" for realistic lighting and materials

## Tuning Guide
- Adjust wing angles for downforce vs speed balance
- Fine-tune brake bias for optimal stopping
- Modify suspension for different track conditions
- Balance gear ratios for acceleration and top speed

## Web App Deployment (GitHub Pages)

This Unity project can be deployed as a WebGL web app on GitHub Pages.

### Setup Steps:
1. Create a new GitHub repository
2. Push this project to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial F1 Racing Game commit"
   git remote add origin https://github.com/yourusername/your-repo-name.git
   git push -u origin main
   ```

3. Enable GitHub Pages in repository settings:
   - Go to Settings → Pages
   - Source: "GitHub Actions"

4. The GitHub Actions workflow will automatically build and deploy the WebGL version

### Access the Web App:
- URL: `https://yourusername.github.io/your-repo-name/`
- Note: WebGL builds are large, ensure your repository stays under GitHub's limits (1GB total, 10GB/month bandwidth)

### Local WebGL Testing:
- In Unity: File → Build Settings → WebGL → Build
- Open the generated index.html in a web browser
1. Open this folder in Unity.
2. Create a scene with starter grid positions and race camera.
3. Attach `WheelSuspension`, `CarPhysics`, `PlayerInput`, `RaceManager`, `RaceHUD`, `VehicleAudio`, and `TireEffects` to the player car.
4. Create a `VehicleDynamics` and `VehicleTuning` asset and assign to the car.
5. Add `RaceUI` and `TuningUI` to a Canvas for cockpit and tuning display.
6. Configure `AIDriver` opponents and `TrackManager` waypoint layout.
7. Place finish line markers and assign `FinishLineTrigger` to the finish line collider.
8. Set HDRP and post-processing for high-end visuals using `HDRPSetup`.
9. Use `AssetManager` to organize imported assets and assign to prefabs.
10. Implement pre-race tuning with `TuningUI` for vehicle adjustments.
11. Test and balance AI difficulty, physics parameters, and race flow.
