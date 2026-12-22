## Oi, sou o Mario Bischoff 👋

[Read in English](https://github.com/mariobischoff/mariobischoff/blob/main/README.en.md)

Sou cientista da computação e trabalho na Força Aérea Brasileira. Nas horas livres, divido meu tempo entre código, impressão 3D e corrida.

### [Inkubo Turn](https://github.com/mariobischoff/inkubo-turn-app) · Fotografia de produtos em 360°

Como fotografar uma peça de todos os lados sem precisar girá-la à mão? Fiz um app em Flutter que controla uma base giratória por Wi-Fi e usa a câmera do próprio celular.

[![Diagrama do Inkubo Turn. O app envia o comando de giro ao ESP8266 e consulta o estado do motor antes de tirar cada foto.](./inkubo-turn.svg)](https://github.com/mariobischoff/inkubo-turn-app)

Para evitar fotos tremidas, o app espera a base parar e aguarda mais **meio segundo** antes de disparar a câmera. Depois de 24, 36 ou 48 fotos, o próprio celular monta o vídeo em MP4.

[Sequência de captura](https://github.com/mariobischoff/inkubo-turn-app/blob/main/lib/main.dart) · [Comunicação por Wi-Fi](https://github.com/mariobischoff/inkubo-turn-app/blob/main/lib/api_service.dart) · [Firmware](https://github.com/mariobischoff/inkubo-turn-app/blob/main/firmware/inkubo_turn.ino)

### Outros projetos

- **[ClinikZap](https://github.com/mariobischoff/clinikzap)** · O paciente escolhe um horário por um link recebido no WhatsApp. O sistema confirma a consulta e envia um lembrete no horário definido pela clínica. `Next.js` `PostgreSQL`
- **[Vital Streak](https://github.com/mariobischoff/vital-streak)** · A câmera lê o visor do aparelho de pressão. O app organiza as medições por dia e gera um relatório em PDF. `Flutter` `Supabase`
- **[Jogo da velha](https://github.com/mariobischoff/tic-tac-toe)** · O servidor reúne dois jogadores em uma sala e mantém os tabuleiros sincronizados a cada jogada. `Vue.js` `Socket.IO`

[LinkedIn](https://www.linkedin.com/in/mario-bischoff-61788618b/) · [E-mail](mailto:mariobischoffneto@gmail.com)
