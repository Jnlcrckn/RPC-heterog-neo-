Sistemas Distribuidos - ESIME Culhuacán IPN

## Estructura del Repositorio
- `src/`: Código fuente en Java del cliente (HttpClient, reintentos y backoff exponencial).
- `scripts/`: Script CGI en Bash para la cotización de divisas con caché de idempotencia.
- `config/`: Configuración del API Gateway en Nginx (Puerto 8080).

## Requisitos y Ejecución
1. Nginx con FastCGI (fcgiwrap) escuchando en `/run/fcgiwrap.socket`.
2. Compilar cliente: `javac src/mx/ipn/esimecu/rpc/ClienteIntegrador.java`
3. Ejecutar cliente: `java -cp src mx.ipn.esimecu.rpc.ClienteIntegrador localhost`
