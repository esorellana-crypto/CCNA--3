# Integridad de datos 
##### Nombre: Edisson Santiago Orellana Remache 
##### Fecha: 06/12/2026
## 1. ¿Qué es la integridad?
La integridad es uno de los tres pilares de la Tririada CIA (Confidencialidad, Integridad y Disponibilidad). Garantiza que la información no sea modificada sin autorización 
## 2. Funciones hash
Una Función hash convierte cualquier dato en una cadena de longitud fija.

Propiedades:
- Determinista 
- Irreversible
- Efecto avalancha 
 ```bash
echo "hola" | sha256sum
```
## 3. Comparación de algoritmos
El tamaño del algoritmo depende de muchos aspectos como MD5, SHA-1 SHA-256, dando como cada uno un tamaño del hash de 128 bits, 160 bits y 256 bits entre si.
![alt text](image-1.png)
## 4. Checksum, HMAC y firma digital
- **Checksum:** detecta errores accidentales.
- **HMAC:** hash + clave secreta (integridad y autenticidad).
- **Firma digital:** hash + clave privada (integridad, autenticidad y no repudio).
## 5. Integridad en redes 
- OSPF (auntenticación de rutas)
- IPsec 
- TLS
## 6. Verificación de archivos descargados
Comando en Windows:

```powershell
Get-FileHash archivo.iso -Algorithm SHA256
```
## 7. Preguntas de repaso

1. ¿Por qué cambiar una letra cambia todo el hash?


- Esto ocurre debido al efecto avalancha, una propiedad matemática diseñada intencionalmente en los algoritmos hash criptográficos.
 
 - Si el hash no tuviera este comportamiento y cambiara de forma predecible, un atacante podría deducir el contenido original observando cómo varía el resultado, rompiendo la seguridad del algoritmo.


2. ¿Un hash protege la confidencialidad o la integridad?


- Por qué protege la integridad: Porque actúa como una huella digital única de los datos; si la información cambia en lo más mínimo, el hash resultante será distinto, alertando inmediatamente de la alteración.


- Su objetivo no es impedir que terceros lean la información, sino comprobar que nadie la haya modificado.


3. ¿Qué ventaja tiene una firma digital sobre un simple hash?


- Es que la firma digital garantiza la autenticidad y el no repudio, mientras que un hash simple solo verifica que los datos no cambiaron.


### ¿Por qué MD5 y SHA-1 ya no se consideran seguros?


Dos archivos distintos que producen el mismo hash existiria colisiones entre ellas. Si un atacante puede crear una colisión, puede reemplazar un archivo legítimo por uno malicioso sin que el hash cambie.


## 8. Checksum, HMAC y firma digital


- **Checksum:** suma de verificación, útil contra errores de transmisión.
- **HMAC:** combina un hash con una clave secreta; solo quien la conoce puede generar un HMAC válido.
- **Firma digital:** el emisor firma el hash con su clave privada y cualquiera lo verifica con la pública.


## 9. Certificados digitales y HTTPS


Un certificado digital une una clave pública con una identidad (por ejemplo: un sitio web) y está firmado por una autoridad certificada.


Cuando entras a un sitio con HTTPS:

1. El servidor envía su certificado.
2. El navegador verifica la firma de la CA y que el dominio coincida.
3. Se establece una sesión TLS cifrada y con integridad protegida.


## 10. Integridad en redes

- **OSPF:** autenticación de rutas para que nadie inyecte rutas falsas.
- **IPsec:** usa HMAC (AH/ESP) para verificar que los paquetes no fueron alterados.
- **TLS:** protege la integridad de los datos entre cliente y servidor.


### Copias de seguridad

Los backups también protegen la integridad: si un archivo se corrompe o
es alterado, se puede restaurar una versión correcta. Conviene verificar
los backups con hashes.


## Conclusión

La integridad es uno de los pilares de la tríada CIA y consiste en
garantizar que la información no sea alterada, corrompida o manipulada sin
autorización. A lo largo de este informe vimos que las amenazas pueden ser
accidentales, como un error de transmisión, o intencionales, como un ataque
de hombre en el medio, por lo que se necesitan mecanismos que permitan
detectar cualquier cambio.


En redes, la integridad se aplica en protocolos como OSPF, que
autentica las rutas; IPsec, que verifica que los paquetes no fueron
modificados; y TLS, que protege los datos entre cliente y servidor.
Finalmente, verificar el hash de un archivo descargado y mantener
copias de seguridad son prácticas sencillas pero fundamentales para
asegurar que la información se conserve íntegra y se pueda recuperar.


![alt text](image-2.png)


![alt text](image-3.png)


![alt text](image-4.png)