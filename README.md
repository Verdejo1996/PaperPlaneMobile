# PaperPlane

**Unity · C# · Android**  
A playable mobile prototype that combines a touch launch with gyroscope steering.

Lanzá un avión de papel desde una ventana y guiá el vuelo entre los edificios. Recogé objetos y aprovechá las corrientes de aire para mantenerte en vuelo.

## Código para explorar

| Sistema | Implementación |
| --- | --- |
| [Lanzamiento y vuelo](Assets/Scripts/PaperPlane_Controller.cs) | Procesa los gestos de inicio, el planeo, los objetos recogidos y las colisiones. |
| [Dirección](Assets/Scripts/Gyro_Controller.cs) | Lee la velocidad angular del dispositivo en `FixedUpdate` y aplica una fuerza lateral al `Rigidbody`. El parámetro `tiltSpeed` controla la sensibilidad. |
| [Estados del juego](Assets/Scripts/Game_Controller.cs) | Al comenzar el vuelo, sustituye el escenario inicial por la ciudad en movimiento. También controla pausa, reanudación y reinicio. |
| [Generación del recorrido](Assets/Scripts/Spawn_Controller.cs) | Combina obstáculos terrestres y aéreos en posiciones aleatorias dentro de rangos configurables. |

## Probar en Android

1. Cloná el repositorio con `git clone https://github.com/Verdejo1996/PaperPlaneMobile.git`.
2. En Unity Hub, abrí `PaperPlaneMobile/` con [Unity 2022.3.62f2](ProjectSettings/ProjectVersion.txt). Esperá a que se importen los recursos y las dependencias.
3. Abrí [`MainMenu.unity`](Assets/Scenes/MainMenu.unity).

Para probar los controles completos necesitás un teléfono con giroscopio y el módulo Android Build Support de Unity. En **File → Build Settings**, seleccioná Android y verificá que [MainMenu y Game](ProjectSettings/EditorBuildSettings.asset) estén habilitadas en ese orden. Con el teléfono conectado y autorizado para desarrollo, usá **Build And Run**.

Iniciá el gesto en el **30 % derecho de la pantalla**, deslizá el dedo y soltalo dentro de esa zona. Girá el teléfono suavemente para dirigir el avión. El editor de escritorio por sí solo no reproduce el gesto y el sensor del dispositivo.

## Pruebas manuales sugeridas

| Acción | Resultado esperado |
| --- | --- |
| Deslizar y soltar dentro de la zona de lanzamiento. | El avión despega y, tras la transición, empieza a desplazarse la ciudad. |
| Girar el teléfono en sentidos opuestos durante el vuelo. | La fuerza lateral cambia de dirección. |
| Tocar el suelo y reiniciar. | Aparece la pantalla de fin de partida y se puede comenzar otro vuelo. |

<details>
<summary>English · Setup and technical overview</summary>

Open `PaperPlaneMobile/` in Unity **2022.3.62f2**. Use Android Build Support and a device with a gyroscope. Keep `MainMenu` first and `Game` second in Build Settings, then use **Build And Run**. Swipe and release within the rightmost 30% of the screen. Rotate the device to steer.

`Gyro_Controller` turns angular velocity into a lateral force. `Game_Controller` switches from the launch scene objects to the scrolling world.

</details>

---

[Santiago Verdejo](https://github.com/Verdejo1996) · [LinkedIn](https://www.linkedin.com/in/santiago-programador/)
