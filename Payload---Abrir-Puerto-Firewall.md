```
// UDP/TCP
String Protocolo = "TCP";
String nombreRegla = "Ejemplo";
int Puerto = 1234;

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

// Agregar regla
Escribir("netsh advfirewall firewall add rule name='" + nombreRegla + "' dir=in action=allow protocol=" + Protocolo + " localport=" + Puerto);
delay(ds);

// Salir
Escribir("exit");
```