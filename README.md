# La semana en dibujos

Juego para grupos. Cada persona responde varias preguntas dibujando en su móvil, y todos los dibujos salen a jugar por un patio animado. No hace falta cuenta ni instalar nada. Basta con abrir un enlace.

## Cómo se publica en GitHub Pages (una sola vez)

1. Entra en GitHub y crea un repositorio nuevo, por ejemplo `semana-en-dibujos`. Márcalo como público.
2. Pulsa **Add file → Upload files**, arrastra `index.html` (y este README si quieres) y pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En **Branch** elige `main` y la carpeta `/ (root)`, y pulsa **Save**.
4. Al cabo de uno o dos minutos la página estará en
   `https://TU-USUARIO.github.io/semana-en-dibujos/`

Ese es el enlace que tienes que guardar. Sirve para todas las semanas.

## Cómo se juega

1. **Quien anima el grupo** abre el enlace en el ordenador (mejor si está proyectado) o en su móvil, escribe su nombre, revisa las preguntas y pulsa **Crear sala**. Aparece un código de 4 letras y un QR.
2. **Los demás** escanean el QR con la cámara del móvil, o abren el enlace y escriben el código. Ponen su nombre y pulsan **Entrar**.
3. Cada uno va dibujando una respuesta por pregunta. Al terminar, ve el patio con los dibujos de todos.
4. En el patio se puede filtrar por pregunta para comentarlas una a una, tocar una figura para ver de quién es, agitarlas, mostrar los nombres y guardar una imagen como recuerdo.

Las preguntas se escriben una por línea y se pueden cambiar cada semana.

## Cosas a tener en cuenta

- El dispositivo que crea la sala es el centro de la partida. Si se cierra esa página, la partida se corta. La página intenta que la pantalla no se apague, y si se recarga sin querer aparece el botón **Recuperar la sala** con los dibujos que ya había.
- Los móviles se conectan entre sí directamente (WebRTC, con la librería PeerJS y su servidor gratuito para encontrarse). No se guarda nada en ningún servidor. Los dibujos solo quedan en el dispositivo que crea la sala hasta que se pulsa **Salir**.
- Funciona mejor si todos están en la misma wifi. Con datos móviles casi siempre funciona, pero alguna red de operador muy restrictiva puede impedir la conexión.
- Si no hay internet o alguien no puede conectarse, está el botón **Jugar en un solo móvil** para ir pasándolo por turnos.
