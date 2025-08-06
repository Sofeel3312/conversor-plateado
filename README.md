🌸💮 conversor-plateado 🌸💮
Conversor de divisas API: 
Permite convertir divisas en tiempo real utilizando una API externa. 
Diseñada de forma amigable y con escalabilidad para futuras integraciones. 

(✿◡‿◡) Funcionalidades principales (✿◡‿◡)
- Conversión de divisas con tasas actualizadas
- Historial de conversiones almacenado en archivo JSON
- Validaciones de entrada numérica y selección de moneda
- Menús visuales alineados para mejorar la experiencia en consola
- Modularización por paquetes: `model`, `service`, `principal`

(👉ﾟヮﾟ)👉  Estructura del proyecto  👈(ﾟヮﾟ👈)
    alura/
├── .mvn/                             # Archivos de configuración Maven Wrapper
├── src/
│   ├── main/
│   │   ├── java/com/conversor/alura/
│   │   │   ├── model/               # Clases de dominio (Moneda, Divisas, ExchangeRateResponse, HistorialCambio)
│   │   │   ├── service/             # Lógica de negocio y consumo de API (ConsumoAPI, ConvierteDatos, HistorialService,          │   │   │   │                        IConvierteDatos)
│   │   │   └── principal/           # Clase principal con menú visual
│   └── test/                        # Pruebas unitarias
├── historial.json                   # Registro de conversiones
├── pom.xml                          # Configuración Maven

⚒️⚙️ ¿Qué se utilizó? ⚒️⚙️
- Java 17
- Maven
- Gson (serialización/deserialización JSON)
- API de tipo de cambio (ExchangeRate-API)

(⌐■_■) Notas técnicas (▀̿ Ĺ̯▀̿ ̿)
- El historial se limpia automáticamente al iniciar si el archivo está corrupto.
- Las divisas están organizadas en un enum escalable para facilitar validaciones.

(❤️ ω ❤️)Elaborado por Fernanda Yadira Fonseca Cruz como parte del programa de formación en Java. (❤️ ω ❤️)
