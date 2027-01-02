<picture><source media="(max-width: 600px)" srcset="arte/clientes-portada-cel.webp"><img src="arte/clientes-portada.webp" width="100%" alt="Clientes, plugin gratis de OPR con 5 skills y 2 agentes. Que regresen, que les contestes bien y que tu marca se vea tuya."></picture>

<p align="center">
  <a href="#instálalo-en-claude"><img src="arte/boton-descargar.webp" height="52" alt="Instalar en Claude"></a>
  <a href="#las-5-skills"><img src="arte/boton-que-trae.webp" height="52" alt="Ver qué trae"></a>
</p>

<p align="center">Gratis. No necesitas cuenta de GitHub ni saber programar.</p>
<p align="center"><sub>Proyecto independiente de OPR Solutions. No está afiliado a Anthropic ni a OpenAI, ni respaldado por ellos.</sub></p>

Muchas ventas se pierden con gente que ya te conoce: el que dejó de venir, el mensaje sin contestar, la cotización que nadie retomó. Este plugin te ayuda a retomarlas.

Un **plugin** es un paquete: lo instalas una vez y te llegan sus 5 skills y sus 2 agentes juntos. Trae 2 programas: uno revisa tus ventas y otro mide si tus colores se leen. No se conectan a internet.

## Las 5 skills

Una skill es una tarea que la IA ya sabe hacer bien. Las usas en el chat de Claude y cada una tiene su página, por si nada más quieres esa.

| Skill | Para qué sirve |
|---|---|
| [**Recupera clientes**](https://github.com/Comunidad-OPR/recupera-clientes) | Encuentra quién te compraba seguido y dejó de venir, y qué escribirle |
| [**Contesta clientes**](https://github.com/Comunidad-OPR/contesta-clientes) | Mensajes, quejas y reseñas, sin inventar lo que no sabe |
| [**Suena a ti**](https://github.com/Comunidad-OPR/suena-a-ti) | Aprende cómo escribes y quita de tus textos lo que suena a IA |
| [**Conoce tu negocio**](https://github.com/Comunidad-OPR/conoce-tu-negocio) | Te entrevista y te deja una ficha para que la IA no empiece de cero |
| [**Diseño con tu marca**](https://github.com/Comunidad-OPR/diseno-con-tu-marca) | Volantes, menús y páginas que se ven de tu negocio |

## Los 2 agentes

<picture><source media="(max-width: 600px)" srcset="arte/clientes-agentes-cel.webp"><img src="arte/clientes-agentes.webp" width="100%" alt="Mensajes entrega una lista de 9 personas que esperan respuesta. Seguimiento dice a 6 que les escribas, a 1 que le hables tú y a 1 que no le escribas."></picture>

Un agente trabaja sobre una carpeta completa, usa varias skills y te deja el resultado en un archivo. Tú lo revisas, porque ninguno manda mensajes, compra ni borra.

**[mensajes](agents/mensajes.md).** Lee los chats que exportaste, encuentra a quién le debes respuesta y deja escrita cada una. Lo delicado te lo deja para que llames tú.

```
Usa el agente mensajes y ponme al día con estos chats.
```

**[seguimiento](agents/seguimiento.md).** Cruza tus ventas, tus cotizaciones y tus chats. Te dice a quién escribirle hoy, a quién todavía no y a quién ya no, y deja escrito cada mensaje.

```
Usa el agente seguimiento. Mandé cotizaciones y varios no me han contestado.
```

**Qué necesitas para los agentes:** Claude Cowork o Claude Code. En el chat normal de Claude y en ChatGPT no corren, aunque las skills sí. Claude Code pide un plan de paga, y Cowork depende de tu plan.

## Instálalo en Claude

<picture><source media="(max-width: 600px)" srcset="arte/clientes-instala-cel.webp"><img src="arte/clientes-instala.webp" width="100%" alt="Tres pasos: descarga el ZIP, prende Code execution and file creation y súbelo en Plugins, Add, Upload plugin."></picture>

1. [Descarga el ZIP](https://github.com/Comunidad-OPR/clientes/releases/latest/download/opr-clientes.zip) y no lo descomprimas.
2. Entra a [claude.ai](https://claude.ai) desde tu computadora. En **Settings > Capabilities**, prende **Code execution and file creation** (en algunas cuentas se llama **Create and edit files**).
3. Abre **Plugins > Add > Upload plugin** y sube el ZIP. Si tu menú dice **Customize**, entra ahí a **Plugins**. Escribe `/` para ver lo que llegó.

Luego abre un chat, sube tus archivos y pide lo que necesitas, por ejemplo:

```
Usa la skill recupera-clientes y dime quién dejó de comprarme.
```

<details>
<summary><b>Si usas Claude Code</b></summary>

```
/plugin marketplace add Comunidad-OPR/clientes
/plugin install opr-clientes@comunidad-opr-clientes
```
</details>

<details>
<summary><b>Si usas ChatGPT</b></summary>

Ahí se usa una skill a la vez. Entra a la página de la que quieras, baja su ZIP y súbelo al chat; cada página dice qué escribir.
</details>

## Los otros plugins

- [Números](https://github.com/Comunidad-OPR/numeros), con 4 skills y 2 agentes. Qué pedir, qué te deja cada cosa y qué revisar antes de firmar.
- [Seguridad](https://github.com/Comunidad-OPR/seguridad), con 3 skills y 2 agentes. Lo que hay que ver antes de compartir, instalar o pagar.

No los hemos probado en una cuenta gratis de Claude. Las skills usan lo que Claude dice que viene en ese plan.

¿Quieres que GitHub te avise cuando lo mejoremos? Con tu cuenta, arriba a la derecha toca **Watch > Custom > Releases**. Y si te sirvió, déjale una **estrella**.

---

<p align="center">Hecho por <a href="https://oprsolutions.mx">OPR Solutions</a> para su comunidad · <a href="https://instagram.com/soyoswaldoopr">@soyoswaldoopr</a><br>Tecnología clara para crecer.</p>
