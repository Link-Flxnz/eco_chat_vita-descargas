# > eco_chat for PS Vita

The PS Vita version of [eco_chat](https://github.com/Link-Flxnz/eco_chat-descargas), a terminal-style chat app.
It uses the same accounts and chats as the Android app and the web, so you can chat from your Vita with friends on their phones.

> homebrew · beta · made by felix_nez / link · [español abajo](#español)

## Features
- 1-on-1 chats and groups, friends and chat requests, new chats and groups from the Vita
- **End-to-end encryption** (X25519 + XChaCha20-Poly1305 with libsodium), the same as the Android app. **In beta**: nobody with crypto experience has reviewed it yet
- Create an account or log in with your email or username
- Its own keyboard: word suggestions, accents by holding a key and all the emojis (hold the comma)
- PIN lock, 6 color themes, chat list styles, English and Spanish
- A sound when a message arrives, also from other chats while you're in one
- A terminal with games: snake, mines, sudoku and **packet**, which you can play over Wi-Fi against an Android phone or another Vita. High scores are shared with the app
- It tells you when there's a new version and downloads it for you

## How to install
1. You need a hacked Vita (HENkaku / Enso) with **VitaShell**
2. Download `eco_chat.vpk` from the **[latest release](https://github.com/Link-Flxnz/eco_chat_vita-descargas/releases/latest)**
3. Copy it to `ux0:` with VitaShell (USB or FTP)
4. In VitaShell, open the VPK and press **X** to install
5. Open eco_chat and create an account or log in

**Updates:** when there's a new version, the app downloads it to `ux0:downloads/eco_chat.vpk`. Install it the same way with VitaShell (homebrew can't install itself).

## Controls
Touch works everywhere. D-pad + **X** to choose, **O** to go back, **START** opens the menu, **SELECT** refreshes.

## Please note
- It needs Wi-Fi and an eco_chat account (free).
- The Vita has no secure storage: the encryption key is saved in `ux0:data/eco_chat/`. Anyone with your Vita and VitaShell could read it. You can close the Vita's session from another device (account > devices).
- **Nothing is permanent:** chats keep only the last messages (300 in 1-on-1, up to 500 in groups), and a new device starts with empty chats.
- The encryption hasn't been reviewed by experts yet: don't share anything sensitive.

## Credits
Made with C + VitaSDK, vita2d, libcurl, OpenSSL and libsodium.
Fonts: Courier Prime and Noto Emoji (SIL Open Font License).
Word list: FrequencyWords (CC BY-SA 4.0).
felix_nez / link · assisted by Claude (Anthropic)

## Free
**Everything on the Vita is free**: chats, groups, encryption, games and customization. Security and privacy will never be paid features.

## Support
If you like eco_chat: [Ko-fi](https://ko-fi.com/link_flxnz) · [Cafecito](https://cafecito.app/link_flxnz) (Argentina)

---

## Español

La versión para PS Vita de [eco_chat](https://github.com/Link-Flxnz/eco_chat-descargas), un chat con estilo de terminal.
Usa las mismas cuentas y chats que la app de Android y la web: puedes chatear desde la Vita con amigos que están en el celular.

> homebrew · beta · hecho por felix_nez / link

### Qué tiene
- Chats 1 a 1 y grupos, amigos y solicitudes de chat, chats y grupos nuevos desde la Vita
- **Cifrado de extremo a extremo** (X25519 + XChaCha20-Poly1305 con libsodium), el mismo de la app de Android. **En beta**: todavía no lo revisó nadie con experiencia en criptografía
- Crear una cuenta o entrar con tu email o tu apodo
- Teclado propio: sugerencias de palabras, tildes manteniendo una tecla y todos los emojis (manteniendo la coma)
- Bloqueo con PIN, 6 colores, estilos de la lista de chats, español e inglés
- Suena cuando llega un mensaje, también de otros chats mientras estás en uno
- Una terminal con juegos: snake, mines, sudoku y **packet**, que se juega por wifi contra un Android o contra otra Vita. Los récords se comparten con la app
- Avisa cuando hay una versión nueva y la descarga

### Cómo instalar
1. Necesitas una Vita con HENkaku / Enso y **VitaShell**
2. Descarga `eco_chat.vpk` del **[último release](https://github.com/Link-Flxnz/eco_chat_vita-descargas/releases/latest)**
3. Cópialo a `ux0:` con VitaShell (USB o FTP)
4. En VitaShell, abre el VPK y aprieta **X** para instalarlo
5. Abre eco_chat y crea una cuenta o entra con la tuya

**Actualizaciones:** cuando hay una versión nueva, la app la descarga en `ux0:downloads/eco_chat.vpk`. Se instala igual, con VitaShell (una app casera no puede instalarse sola).

### Controles
Se puede tocar todo. Cruceta + **X** para elegir, **O** para volver, **START** abre el menú, **SELECT** actualiza.

### Aviso
- Necesita wifi y una cuenta de eco_chat (gratis).
- La Vita no tiene almacenamiento seguro: la llave del cifrado se guarda en `ux0:data/eco_chat/`. Quien tenga tu Vita y VitaShell podría leerla. Puedes cerrar la sesión de la Vita desde otro dispositivo (cuenta > dispositivos).
- **Nada es permanente:** los chats guardan solo los últimos mensajes (300 en los 1 a 1, hasta 500 en los grupos), y en un dispositivo nuevo los chats empiezan vacíos.
- El cifrado todavía no lo revisaron expertos: no compartas información sensible.

### Créditos
Hecho con C + VitaSDK, vita2d, libcurl, OpenSSL y libsodium.
Letras: Courier Prime y Noto Emoji (SIL Open Font License).
Lista de palabras: FrequencyWords (CC BY-SA 4.0).
felix_nez / link · asistencia: Claude (Anthropic)

### Gratis
**En la Vita todo es gratis**: chats, grupos, cifrado, juegos y personalización. La seguridad y la privacidad nunca se van a cobrar.

### Apoyar
Si te gusta eco_chat: [Ko-fi](https://ko-fi.com/link_flxnz) · [Cafecito](https://cafecito.app/link_flxnz) (Argentina)
