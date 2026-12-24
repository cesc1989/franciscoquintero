---
layout: posts
title: Me hicieron Subscription Bombing en Enlacito
category: general
date: 2026-12-24 16:10:00 -05
description: Por una llave filtrada fui víctima de subscription bombing en un servicio que mantengo.
---

## Resumen de Eventos

- Correo de Resend de uso de cuota diaria en 80%
- **Correo de Resend de uso de cuota diaria en 100%**
- Más de 100 registros en <a href="https://enlacito.co" target="_blank">Enlacito con correos diferentes</a>
- Anormal número de visitas en Umami
- Claudio nota correos ligeramente similares
- Cuando reviso base de datos todos son "Test User"
- Se configura CloudFlare Turnstile
- Claudio hace PR donde se implementa
- Me registro después del despliegue
- 5 horas después no hubo más registros

## Historia

El Lunes 14 de Diciembre estaba manejando el carro cuando me llegó la notificación de correo a Gmail de que el uso de Resend estaba al 80%. Me pareció raro pero no le di mayor importancia. Minutos después llegó otra notificación de que el uso ya estaba al 100%. Esta vez sí me preocupé.

Llegué a la casa y, después de haberme organizado, cogí el computador y empecé a revisar.

La subida había empezado el Sábado 12 de Diciembre. Lentamente, fue creciendo y creciendo hasta que el Lunes el abuso se dio a todo nivel.

![Spike en Resend el día de mayor abuso del subscription bombing](/assets/subs-bombing/01.resend.spike.png)

Fue muy extraño así que fui a revisar también en <a href="https://umami.is/" target="_blank">Umami</a> si es que había un pico de visitas y correspondí a alguna cosa viral en redes sociales. Sí lo hubo pero igual no me tranquilizó.

![Spike en Umami el día de mayor abuso del subscription bombing](/assets/subs-bombing/02.umami.spike.png)

Así que fui a la página de Eventos del admin de Enlacito, tomé una lista de correos y se la pasé a Claudio. Este fue el que me dijo que podría estar siendo víctima de un <a href="https://blog.barracuda.com/2026/11/16/subscription-bombing-inbox-flood-attack" target="_blank">Subscription Bombing</a>.

Básicamente estaba siendo atacado a un ritmo lento pero seguro. Iniciaron primero haciendo registros para ver si habría algo que los detuviera. Como no encontraron resistencia fueron escalando el ataque hasta agotar los recursos (el límite de Resend).

El ataque no estaba robando nada mío. Lo más probable es que estuvieran spameando a los correos usados para impedir que les llegara alguna notificación más importante (aviso bancario, por ejemplo).

## Causa

Nada de mi VPS había sido vulnerado. Nunca en ningún commit guardé las envs de producción. ¿Entonces cómo accedieron a la key de <a href="https://resend.com/" target="_blank">Resend</a>? Pasó en el lugar menos esperado.

Llevo un repositorio público de notas (ahora ya privado). Su naturaleza pública me forzaba a ser cuidadoso con lo que escribía. De esa forma siempre fui consciente de que no podía dejar llaves públicas ni secrets. Y así fue. Nunca las escribí directamente.

¿Entonces el error? **El error fue que en una nota pegué la salida de un comando del VPS**. Dicha salida incluía la secret key de Resend. Como no lo escribí sino que copié y pegué no me di cuenta que el valor estaba expuesto.

Al quedar esa llave expuesta un bot la encontró y empezó a probar.

Me di cuenta de este fallo porque en los logs de Resend encontré esta petición fallida:

![Spike en Umami el día de mayor abuso del subscription bombing](/assets/subs-bombing/04.ghbot.png)

Ahí descubrí dónde estaba la falla y a los segundos Claudio también encontró el culpable: mi repo de notas.

## Correcciones

Enseguida tomamos acciones. Yo borré la key y creé una nueva, además limpié las notas y volví el repo privado. Claudio implementó un <a href="https://www.cloudflare.com/products/turnstile/" target="_blank">Turnstile (Captcha) de Cloudflare</a>. Una vez montado todo se calmó. Los registros siguieron funcionando y no quedó nada expuesto.

![Spike en Umami el día de mayor abuso del subscription bombing](/assets/subs-bombing/03.resend.bombing.png)

Después de mi registro de pruebas no hubo más y el sitio volvió a su normalidad.

## Aprendizajes

**Esta experiencia me hizo reforzar la idea de que en todo página donde haya un form y se envíe correo debe haber un Captcha. Los bots están al acecho de esos formularios**. También de que debo tener mis repos de notas privados. Si necesito acceso desde el celular, pues inicio sesión.

Finalmente, hay que ser constante en cómo se distribuyen las llaves privadas. Nunca pasar por correo ni por WhatsApp. Copiar del servicio en el destino donde estarán guardadas y en ningún otro lado. En esta época de la IA donde cada rato hay vulnerabilidades, hay que estar atento a lo más mínimo.

Lección aprendida.
