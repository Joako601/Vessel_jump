<p align="center">
  <img src="docs/assets/banner.svg" alt="Vessel Jump: tú eres la máscara. Una máscara blanca con cuernos dorados salta frente a la luna, sobre unos pinchos, hacia un guardia armado." width="100%">
</p>

# Vessel Jump

![Godot 4.6](https://img.shields.io/badge/Godot-4.6-lightgrey)
![GDScript](https://img.shields.io/badge/lenguaje-GDScript-lightgrey)
[![Todos los derechos reservados](https://img.shields.io/badge/licencia-todos%20los%20derechos%20reservados-lightgrey)](LICENSE)

Vessel Jump es un juego 2D para computadora en el que controlas a Ixchel, una máscara encerrada en un
calabozo. Te lanzas con el mouse, absorbes la vida de los soldados y buscas al hechicero que te encerró.

## Estado

Lo presentamos en la Global Game Jam 2026. Tiene un nivel, con introducción y final, y no hay una versión
publicada para descargar.

## Capturas

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/capturas-oscuro.png">
    <img src="docs/assets/capturas-claro.png" alt="Dos ventanas del juego. En la primera, un hechicero invoca a la máscara frente a la luna. En la segunda, la máscara está en el suelo del calabozo mientras un soldado le dispara." width="100%">
  </picture>
</p>

## Cómo se juega

1. Mantén presionado el clic izquierdo sobre la máscara.
2. Arrastra en dirección contraria a donde quieres ir. Una línea muestra la trayectoria.
3. Suelta para lanzarte.

En el aire puedes agarrar la máscara una vez más: el tiempo se vuelve lento y eliges otra dirección. El salto
se recupera al tocar el suelo.

| Qué pasa | Efecto en tu vida, de 100 |
|---|---|
| Cada segundo | −1 |
| Te da un disparo | −10 |
| Tocas los pinchos | −40 |
| Absorbes a un soldado | +30 |

Mientras absorbes a un soldado no recibes daño. Ganas al llegar con el hechicero.

## Inicio rápido

Necesitas [Godot 4.6](https://godotengine.org/download/archive/4.6-stable/), la edición estándar.

```bash
git clone https://github.com/Joako601/Vessel_jump.git
```

1. Abre Godot, elige **Importar** y selecciona `project.godot`.
2. Espera a que termine de importar los recursos.
3. Presiona <kbd>F5</kbd>. Debe aparecer el menú con el botón **PRESS START**.

La introducción se salta con doble clic. El proyecto incluye una configuración para exportar a Windows, que
necesita las plantillas de exportación de Godot.

## Arquitectura

Cada pantalla es una escena de Godot, y la máscara avisa a la barra de vida mediante señales.

```mermaid
flowchart LR
    menu["Menu"]
    intro["intro"]
    nivel["escena_principal"]
    final["final"]
    fin["Game Over"]

    menu -->|PRESS START| intro
    intro -->|doble clic o 60 s| nivel
    nivel -->|llegas al hechicero| final
    nivel -->|vida en 0| fin
    fin -->|RESTART| nivel
```

| Archivo | Responsabilidad |
|---|---|
| `escenas/personaje.gd` | Lanzamiento, salto en el aire, trayectoria y vida de la máscara |
| `soldier1.gd` | Puntería, disparo y muerte de los soldados |
| `escenas/proyectil.gd` | Movimiento y daño de los disparos |
| `escenas/hechicero.gd` | Detecta tu llegada y muestra el final |
| `hud.gd` | Barra de vida y pantalla de Game Over |

## Limitaciones conocidas

- Solo se juega con mouse. No tiene pausa ni opciones de sonido.
- La pantalla final no tiene un botón para volver al menú.
- Quedaron archivos sin usar: escenas y scripts de prueba, tres `.tmp` e imágenes repetidas. Las copias hacen
  que Godot muestre avisos al importar.
- `proyectil_soldado.gd` tiene un error de sintaxis, pero el juego no lo usa.
- No tiene pruebas automáticas.

## Equipo

- **Joaquin Uriona**, Backend Developer Jr. [GitHub](https://github.com/Joako601) · [LinkedIn](https://www.linkedin.com/in/joaquin-uriona-3b47133ab/)
- **Emilio Arellano**. [GitHub](https://github.com/Eacvellano)
- **Jesus Omar Uc Dominguez**. [GitHub](https://github.com/JesusUc18)
- **Ariff Medina**. [GitHub](https://github.com/AriffMedina)
- **Mateo Martin**. [GitHub](https://github.com/mateomartin21)

## Origen de los recursos

La música se generó con Suno, y al menos dos imágenes de la máscara, con ChatGPT. No guardamos un registro del
origen de los demás gráficos y sonidos, y algunos parecen venir de paquetes de terceros. Si reconoces un
recurso tuyo, abre un [issue](https://github.com/Joako601/Vessel_jump/issues) para darte crédito o retirarlo.

## Licencia

[Todos los derechos reservados](LICENSE). Puedes leer el código, pero no copiarlo ni reutilizarlo sin permiso
escrito de sus autores. Los recursos de terceros pertenecen a sus autores.
