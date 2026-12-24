# ¿Qué hora es la correcta? · Revisa tus avisos con GPT-6.3 Astra

[![¿Qué hora es la correcta? Encuentra el error en los avisos antes de enviarlos](guia/assets/banner-es.jpg)](https://inematds.github.io/astra63-produtividade/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Un ejemplo breve para cuando envías avisos de clases, eventos o citas y te preocupa equivocarte con la hora o el enlace. Hay tres avisos de un taller ficticio: la página oficial, una invitación internacional y un recordatorio. Intenta encontrar los errores en el navegador y compara lo que encontraste con la respuesta que dio GPT-6.3 Astra, la IA de OpenAI, a esos mismos avisos. Luego copia la instrucción que te dejamos para revisar los tuyos. Para el reto solo necesitas un navegador. Para revisar tus avisos, usa la IA que ya utilizas.

## 📖 Guía de uso

Guía completa: **https://inematds.github.io/astra63-produtividade/guia/es/**

Haz el reto en el navegador: https://inematds.github.io/astra63-produtividade/kit/

<!-- VIDEO: astra63-produtividade -->

## Empieza pegando esta instrucción en tu IA

```text
Quiero revisar si mis avisos sobre el mismo evento dicen lo mismo. No envíes, publiques ni cambies nada. Solo señala lo que encuentres.

1. Pídeme primero el texto del aviso oficial, con la fecha, la hora, la ciudad o la zona horaria y el enlace. Espera mi respuesta.
2. Luego pídeme los demás avisos, uno por uno. Recuérdame que quite los nombres y los números de teléfono.
3. Si algún aviso no indica la zona horaria, pregúntame cuál es. No la adivines.
4. Convierte todas las horas a la zona horaria del aviso oficial y muestra el cálculo. Revisa también si cambia la fecha.
5. Haz una tabla que muestre el aviso, el fragmento de ese aviso, el fragmento del aviso oficial, el error y el cambio mínimo para corregirlo.
6. Haz una segunda lista con lo que parece distinto, pero es correcto. Por ejemplo, 16 h UTC y 13 h en Brasilia. Explica por qué.
7. Al final, dime qué no pudiste verificar, por ejemplo, si el enlace abre la página correcta.
Usa un lenguaje sencillo.
```

## Límites

- El taller es ficticio y solo se usaron tres avisos breves.
- Astra respondió una vez a cada una de las dos instrucciones: la de la prueba y la que aparece arriba. No medimos el tiempo.
- La instrucción compara textos. Abrir el enlace y enviar el mensaje sigue siendo tarea tuya.

## Cuánto cuesta

La guía, el reto y la instrucción lista para usar son gratis, sin registro. Para revisar tus avisos, usas el chat con IA que ya tienes, y eso cuenta en el límite de tu plan. El kit no cobra por uso. Si tu IA es de pago, revisa el precio en el sitio oficial.

- **🧠 IA:** Compara tus avisos con el oficial, convierte las zonas horarias y señala la corrección más pequeña. Cada conversación consume el límite del plan de la IA que usas.
- **⚙️ Programa, sin IA:** El reto de los tres avisos funciona en el navegador y revisa lo que marcaste con un cálculo simple, sin llamar a ninguna IA.

## Qué incluye el kit

Este kit te ayuda a practicar con tres avisos de ejemplo y a pedirle a tu IA que compare tus avisos con el aviso oficial antes de enviarlos. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[El reto de los tres avisos](kit/index.html)**: muestra tres avisos de un taller ficticio, revisa lo que marcaste, te da una pista si te equivocas por primera vez y explica la respuesta.
- **[La instrucción lista para usar con tus avisos](kit/pedido-pronto.txt)**: le indica a tu IA que compare cada aviso con el aviso oficial, pase las horas a la misma zona horaria y señale la corrección más pequeña posible, sin enviar nada.

**Qué más incluye**

- **[Ejemplo de respuesta a la instrucción lista para usar](kit/pedido-pronto.txt)**: muestra la respuesta de Astra a la instrucción lista para usar: cómo convirtió las horas, la tabla de errores y lo que dejó sin revisar.
- **[La respuesta de Astra al reto](kit/oficina.txt)**: incluye el texto breve tal como lo entregó Astra, donde confirma que la invitación es correcta y señala los dos errores del recordatorio.
- **[Manual para crear el reto desde cero](PLAYBOOK.es.md)**: te enseña a recrear la página del reto con el código completo, una instrucción para tu IA y una prueba para comprobar que funciona.

---

## Instalación técnica

Necesitas un navegador y, para ejecutarlo en tu computadora, `git` y Python 3. No se necesita una clave de API.

```sh
git clone https://github.com/inematds/astra63-produtividade.git
cd astra63-produtividade
python3 -m http.server 8091 --bind 127.0.0.1
```

Abre http://127.0.0.1:8091/kit/

| Archivo | Qué es |
|---|---|
| `kit/index.html` | el reto con tres avisos, cuatro opciones para marcar y la explicación |
| `kit/oficina.txt` | la respuesta de GPT-6.3 Astra a la primera instrucción, sin editar |
| `kit/pedido-pronto.txt` | la instrucción de arriba con los tres avisos y la respuesta, sin editar |
| `guia/` | esta explicación en tres idiomas |

El kit está en portugués, incluidos los botones y las opciones.

Para probarlo, marca solo «Horário do lembrete» y «Link do lembrete» y haz clic en «Conferir». El resultado esperado es «Acertou. Os dois erros estão no lembrete.»

## El proceso de principio a fin

1. 🧠 Escribir los tres avisos y decidir cuál es el oficial · `kit/index.html`
2. 🤖 Pedirle a Astra que revise los avisos · respuesta en `kit/oficina.txt`
3. ⚙️ Comprobar las opciones que marcaste con el mismo cálculo de zonas horarias · botón «Conferir»
4. 🤖 Revisar tus avisos con tu IA · instrucción de arriba
5. 🧠 Leer los fragmentos, corregir los errores, abrir el enlace y solo entonces enviar el mensaje

Para crearlo desde cero, consulta el [PLAYBOOK](PLAYBOOK.es.md). Sobre el modelo, lee el [anuncio de OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/).
