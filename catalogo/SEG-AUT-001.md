---
id: SEG-AUT-001
titulo: No guardar el JWT en localStorage
tema: AUT
estado: Verificado
cwe: [CWE-922, CWE-1004]
ultima_revision: 2026-12-21
---

# SEG-AUT-001 · No guardar el JWT en localStorage

**Estado:** Verificado. Las referencias respaldan la afirmación de origen.

**Punto a revisar:** ¿el frontend guarda el JWT u otro token de sesión en `localStorage` o `sessionStorage`? La alternativa respaldada es que el backend lo envíe en una cookie con `HttpOnly`, `Secure` y `SameSite=Strict` (o `Lax` si la sesión debe mantenerse al llegar desde un enlace externo), o usar un patrón Backend-for-Frontend.

**Por qué:** `localStorage` y `sessionStorage` son accesibles para cualquier JavaScript del mismo origen, así que un solo XSS expone todos los tokens guardados ahí. Una cookie `HttpOnly` no se puede leer desde scripts.

**Aplicabilidad:** aplica a apps web que manejan la sesión en el navegador, como una SPA con su propia API. No aplica igual a clientes que no son navegador (apps móviles nativas, servicios backend), que usan el almacenamiento seguro de su plataforma. Si el frontend y la API están en sitios distintos, `SameSite` puede impedir que la cookie viaje: revisa la arquitectura antes de cambiar.

**Límites:** `HttpOnly` solo protege la confidencialidad de la cookie. Un XSS todavía puede hacer peticiones autenticadas desde el navegador de la víctima, así que el XSS se previene aparte (escape de salidas, CSP). `SameSite` es una defensa parcial contra CSRF y no reemplaza los tokens CSRF. Como refuerzo, MDN sugiere el prefijo `__Host-` y una vida corta con `Max-Age`.

**Cómo validarlo:**
1. Busca en el código llamadas a `localStorage.setItem` o `sessionStorage.setItem` que guarden tokens.
2. Revisa dónde el backend emite el token en el login: debe ir en `Set-Cookie` con `HttpOnly`, `Secure` y `SameSite`.
3. En el navegador, DevTools > Application: no debe haber tokens en Local Storage ni Session Storage.
4. En la consola, `document.cookie` no debe mostrar la cookie de sesión.

**Referencias:**
- [OWASP HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html), sección Local Storage
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html), secciones HttpOnly Attribute, SameSite Attribute y HTML5 Web Storage API
- [CWE-922: Insecure Storage of Sensitive Information](https://cwe.mitre.org/data/definitions/922.html)
- [CWE-1004: Sensitive Cookie Without 'HttpOnly' Flag](https://cwe.mitre.org/data/definitions/1004)
- [MDN: Secure cookie configuration](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/Cookies)

**Origen:** reel de @veratecno360 en Instagram (fecha no visible).

**Última revisión:** 2026-12-21.
