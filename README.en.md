## Hi, I’m Mario Bischoff 👋

[Ler em português](https://github.com/mariobischoff)

I’m a computer scientist working at the Brazilian Air Force. Outside work, I split my time between coding, 3D printing and running.

### [Inkubo Turn](https://github.com/mariobischoff/inkubo-turn-app) · 360° product photography

How do you photograph a part from every angle without turning it by hand? I built a Flutter app that controls a motorized turntable over Wi-Fi and takes photos with the phone’s camera.

[![Inkubo Turn diagram. The app tells the ESP8266 to rotate the turntable and checks the motor status before each shot.](./inkubo-turn.svg)](https://github.com/mariobischoff/inkubo-turn-app)

To avoid motion blur, the app waits for the turntable to stop, then gives it another **half second** to settle before taking the shot. After 24, 36 or 48 photos, the phone assembles the frames into an MP4 video.

[Capture sequence](https://github.com/mariobischoff/inkubo-turn-app/blob/main/lib/main.dart) · [Wi-Fi client](https://github.com/mariobischoff/inkubo-turn-app/blob/main/lib/api_service.dart) · [Firmware](https://github.com/mariobischoff/inkubo-turn-app/blob/main/firmware/inkubo_turn.ino)

### Other projects

- **[ClinikZap](https://github.com/mariobischoff/clinikzap)** · Patients pick a time through a WhatsApp link, then receive a confirmation and a reminder at a time set by the clinic. `Next.js` `PostgreSQL`
- **[Vital Streak](https://github.com/mariobischoff/vital-streak)** · The app reads a blood pressure monitor’s display with the phone camera, tracks daily readings and generates a PDF report. `Flutter` `Supabase`
- **[Tic-tac-toe](https://github.com/mariobischoff/tic-tac-toe)** · The server pairs two players in a room and keeps their boards in sync with each move. `Vue.js` `Socket.IO`

[LinkedIn](https://www.linkedin.com/in/mario-bischoff-61788618b/) · [Email](mailto:mariobischoffneto@gmail.com)
