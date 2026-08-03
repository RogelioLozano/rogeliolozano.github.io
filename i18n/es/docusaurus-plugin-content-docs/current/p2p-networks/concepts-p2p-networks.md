---
sidebar_position: 1
---

# Conceptos relevantes de redes Peer-to-Peer

Una red P2P es un sistema distribuido. La usamos para compartir datos entre nodos del sistema sin tener un servidor central que gestione las políticas de movimiento, almacenamiento, etc. de los datos entre nodos.

Surgen cuatro conceptos importantes:

1. **Confidencialidad**. ¿Cómo aseguramos que los datos que enviamos son confidenciales? Si envío los datos de mi cuenta bancaria, no quiero que nadie los vea. Para eso usamos criptografía para cifrar el mensaje y solo permitir que el destinatario previsto lo lea.

2. **Integridad**. Aunque enviemos datos que no nos importe que otros vean, queremos estar seguros de que los datos no han sido manipulados.

3. **No repudio**. Queremos usar un mecanismo para asegurar que si alguien envió un mensaje, no pueda mentir y decir que no lo envió; queremos garantizar que una vez enviado, queda registrado y todos sabemos qué y quién lo envió.

4. **Autenticación**. Queremos asegurarnos de que cuando recibamos un mensaje, el remitente es quien dice ser. Si A envió un mensaje, autenticamos el mensaje para verificar si realmente fue A quien lo envió.
