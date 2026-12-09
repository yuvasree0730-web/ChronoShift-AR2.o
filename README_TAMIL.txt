CHRONOSHIFT AR - FULL INTERACTIVE PROTOTYPE
==========================================

WHAT IS INCLUDED
- Three time periods: Past, Present, Future
- Tamil Nadu-inspired learning scenes: Brihadeeswarar-inspired temple, Kallanai-inspired dam, Kanchipuram-inspired temple and palace model
- Chennai-inspired present scene: metro station, flyover, office and apartment buildings
- Speculative future scene: green smart towers, service robots and flying electric mobility concept
- Third-person character, keyboard movement, mobile touch movement
- Tap/click objects or move close and press E to see engineering notes
- Optional live camera background with 3D scene overlay
- Maven / Spring Boot Eclipse project and Dockerfile

REQUIREMENTS
- JDK 17
- Eclipse IDE with Maven support (Eclipse Enterprise Java/Web Developers recommended)
- Internet access: Three.js is loaded from jsDelivr CDN

IMPORT INTO ECLIPSE
1. Extract this ZIP.
2. Open Eclipse.
3. File > Import > Maven > Existing Maven Projects.
4. Browse to the extracted ChronoShiftAR_Full folder.
5. Select the pom.xml project and click Finish.
6. Wait for Maven dependencies to download.
7. Open src/main/java/com/chronoshift/ChronoShiftApplication.java.
8. Right click > Run As > Java Application (or Spring Boot App).
9. Open http://localhost:8080 in Chrome or Edge.

CONTROLS
- Arrow keys or W/A/S/D: move
- E: interact with nearest structure
- Tap/click a structure: open engineering details
- Mobile: on-screen directional pad
- Camera AR: open camera behind the 3D overlay
- 3D Mode: stop camera and return to rendered world
- Time Gates: return to selection screen

CAMERA / MOBILE
- Browser camera permission is required.
- getUserMedia camera access requires HTTPS or localhost.
- On laptop use http://localhost:8080.
- On phone use the deployed HTTPS URL. Opening the laptop's plain HTTP LAN IP on a phone may be blocked by browser security.
- On some phones, select the rear camera if the browser offers a camera switch.

DOCKER
docker build -t chronoshift-ar .
docker run --rm -p 8080:8080 chronoshift-ar
Then visit http://localhost:8080

GITHUB
Create an empty GitHub repository, then from this project folder:
git init
git add .
git commit -m "ChronoShift AR full prototype"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main

DEPLOYMENT
Deploy the Dockerfile on a container host that supports Docker and provides HTTPS.
GitHub Pages can host static files but cannot run this Spring Boot Docker container.
After deployment, open the HTTPS public URL on both laptop and phone.

IMPORTANT TECHNICAL LIMITS
This is a complete interactive browser-based 3D prototype, not a production-grade spatial AR system.
Camera mode is live video passthrough with a 3D overlay. It does NOT yet perform real-world plane detection, persistent world anchors, marker tracking, depth occlusion, or place virtual structures stably on detected floors.
The 3D architecture models are procedural illustrative models for a prototype, not surveyed photogrammetry or construction drawings. Historical and engineering details should be checked against authoritative sources before academic submission.
For full spatial AR, a later ARCore/WebXR hit-test or image-target tracking implementation is needed, and device/browser support varies.

UPGRADED CAMERA & 3D SCENE CONTROLS
-----------------------------------
Laptop / PC:
- WASD or Arrow keys: move the character relative to the current view direction.
- Hold the left mouse button and drag over the 3D scene: rotate the view around the character (360-degree look-around).
- E: open engineering information for a nearby structure.
- Click a structure: view its learning details.
- Time Gates: return to the Past / Present / Future selection screen.

Mobile:
- Drag a finger over the 3D scene to look around.
- Use the on-screen arrow pad to move.
- Tap a structure to view its engineering details.

The upgraded scenes use detailed procedural 3D geometry. They are educational visual models, not photogrammetry or exact surveyed replicas of real locations. Mouse/touch look rotates the camera; the buildings and environment stay fixed in place.

IMPORTANT FOR DEPLOYMENT AFTER THIS UPDATE
------------------------------------------
This ZIP contains updated source code. The already deployed Render website will not change until you rebuild the Docker image and push the updated image to Docker Hub, then redeploy the Render service.
CHRONOSHIFT AR – DEPLOYMENT DETAILS

Project Name: ChronoShift AR – Interactive Time Travel Through Augmented Reality

GitHub Repository:
https://github.com/yuvasree0730-web/ChronoShift-AR2.0

Live Website (Render):
https://chronoshift-ar-8vle.onrender.com/

Deployment Platform: Render

Containerization: Docker

Backend: Java Spring Boot

Frontend: HTML, CSS, JavaScript, Three.js

Build Tool: Maven

Project Environments:

- Past – Chola, Pallava and Kallanai engineering heritage
- Present – Chennai, Metro and Bridges
- Future – Robotics, Green City and Smart Buildings

Deployment Status: Successfully deployed on Render.
