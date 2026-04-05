# ✈️ AENA Llegadas T1 MAD — App Android

App nativa Android (Kotlin) que muestra en tiempo real los vuelos que **llegan a la Terminal 1 del Aeropuerto Adolfo Suárez Madrid-Barajas (MAD)**, consultando los datos publicados por AENA.

---

## 📱 Capturas de pantalla (descripción)

| Pantalla principal | Detalle de vuelo |
|---|---|
| Lista de llegadas con resumen (total, aterrizados, retrasados, cancelados), filtros por chip y búsqueda | Ficha completa del vuelo: origen, horarios, terminal, puerta, cinta de equipaje |

---

## 🗂 Estructura del proyecto

```
AenaT1App/
├── app/
│   ├── src/main/
│   │   ├── AndroidManifest.xml
│   │   ├── java/com/aena/t1arrivals/
│   │   │   ├── model/
│   │   │   │   └── Flight.kt          ← Modelos de datos (Flight, FlightStatus, FlightSummary)
│   │   │   ├── network/
│   │   │   │   └── AenaFlightScraper.kt  ← Obtiene datos de AENA + datos demo
│   │   │   ├── data/
│   │   │   │   └── FlightRepository.kt   ← Capa repositorio
│   │   │   └── ui/
│   │   │       ├── MainActivity.kt        ← Pantalla principal
│   │   │       ├── FlightDetailActivity.kt← Ficha de vuelo
│   │   │       ├── FlightViewModel.kt     ← ViewModel con filtros y búsqueda
│   │   │       └── FlightAdapter.kt       ← RecyclerView adapter
│   │   └── res/
│   │       ├── layout/
│   │       │   ├── activity_main.xml
│   │       │   ├── activity_flight_detail.xml
│   │       │   └── item_flight.xml
│   │       ├── values/
│   │       │   ├── colors.xml   ← Paleta corporativa AENA (azul #0A3D91, dorado #F5A623)
│   │       │   ├── strings.xml
│   │       │   └── themes.xml
│   │       ├── menu/main_menu.xml
│   │       └── xml/network_security_config.xml
│   └── build.gradle
├── build.gradle
├── settings.gradle
└── gradle.properties
```

---

## 🛠 Cómo abrir y compilar en Android Studio

### Requisitos
- **Android Studio** Hedgehog (2023.1) o superior
- **JDK 17**
- **Gradle 8.2** (descarga automática)
- SDK mínimo: Android 8.0 (API 26)
- SDK objetivo: Android 14 (API 34)

### Pasos
1. Clona o descomprime el proyecto
2. Abre Android Studio → **File > Open** → selecciona la carpeta `AenaT1App`
3. Deja que Gradle sincronice las dependencias
4. Conecta un dispositivo o inicia un emulador (API 26+)
5. Pulsa ▶️ **Run**

---

## 🌐 Obtención de datos de AENA

### Situación real de la API de AENA

AENA **no dispone de una API pública oficial** con autenticación estándar. Los datos de vuelos se publican en:

```
https://www.aena.es/es/infovuelos.html
```

La app intenta obtener los datos mediante **web scraping con Jsoup** de las páginas de Infovuelos de AENA, que son los mismos datos que ve el usuario en la web pública.

### URLs consultadas

```
https://www.aena.es/es/vuelos/infovuelos.html
  ?aeropuerto=MAD&tipo=llegadas&terminal=T1&fecha=DD/MM/YYYY

https://www.aena.es/es/adolfo-suarez-madrid-barajas/vuelos/
  llegadas-aeropuerto.html?terminal=T1
```

### Fallback con datos realistas

Si AENA no es accesible (sin conexión, mantenimiento, cambio de estructura HTML), la app muestra **datos de demostración realistas** — vuelos reales que operan en T1 MAD con horarios calculados relativamente a la hora actual. El usuario lo puede usar igualmente para entender la interfaz.

### ⚠️ Nota importante sobre el scraping

El scraping de sitios web es legalmente sensible. Esta app:
- Solo accede a datos **públicos** (no requiere login)
- Usa exactamente los mismos datos que un usuario vería en su navegador
- Para uso en producción, se recomienda contactar con AENA para solicitar acceso oficial a datos: `datos.abiertos@aena.es`

### Alternativa recomendada para producción: AviationStack

Para una solución robusta y oficial en producción, sustituye `AenaFlightScraper` por la API de **AviationStack** (plan gratuito: 500 req/mes):

```kotlin
// En AenaFlightScraper.kt, reemplaza fetchHtml() por:
val url = "http://api.aviationstack.com/v1/flights" +
    "?access_key=TU_API_KEY" +
    "&arr_icao=LEMD" +       // Madrid-Barajas ICAO
    "&arr_terminal=T1" +
    "&flight_status=active"
```

Registro gratuito en: https://aviationstack.com

---

## ✨ Funcionalidades

| Feature | Descripción |
|---|---|
| 📊 **Resumen en tiempo real** | Contador de vuelos totales, aterrizados, retrasados y cancelados |
| 🔍 **Búsqueda** | Por número de vuelo, aerolínea u origen |
| 🏷 **Filtros por chip** | Todos / Aterrizado / Previsto / Retrasado / Cancelado |
| 🔄 **Pull-to-refresh** | Desliza hacia abajo para actualizar |
| 📋 **Ficha de vuelo** | Detalle completo al tocar un vuelo |
| 🎨 **Estados con color** | Verde (aterrizado), naranja (retraso), rojo (cancelado), azul (llegando) |
| ✈️ **Código compartido** | Identifica vuelos en codeshare |
| 📡 **Fallback offline** | Datos demo cuando no hay conexión |

---

## 📦 Dependencias principales

| Librería | Versión | Uso |
|---|---|---|
| Kotlin | 1.9.22 | Lenguaje principal |
| AndroidX AppCompat | 1.6.1 | Compatibilidad |
| Material Components | 1.11.0 | Chips, Cards, AppBar |
| RecyclerView | 1.3.2 | Lista de vuelos |
| SwipeRefreshLayout | 1.1.0 | Pull-to-refresh |
| OkHttp | 4.12.0 | Cliente HTTP |
| Retrofit | 2.9.0 | Capa de red |
| Jsoup | 1.17.2 | Parsing HTML de AENA |
| Coroutines | 1.7.3 | Llamadas async |
| ViewModel + LiveData | 2.7.0 | Arquitectura MVVM |

---

## 🏗 Arquitectura

```
UI Layer          → MainActivity, FlightDetailActivity, FlightAdapter
ViewModel Layer   → FlightViewModel (filtros, búsqueda, estado UI)
Repository Layer  → FlightRepository (orquesta fuente de datos)
Network Layer     → AenaFlightScraper (OkHttp + Jsoup)
Model Layer       → Flight, FlightStatus, FlightSummary
```

Patrón **MVVM** con **LiveData** observable y **Coroutines** para operaciones asíncronas.

---

## 📋 Permisos requeridos

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

---

## 🔧 Personalización

### Cambiar terminal
En `AenaFlightScraper.kt`:
```kotlin
private const val TERMINAL = "T1"  // Cambia a "T2", "T4", etc.
```

### Cambiar aeropuerto
```kotlin
private const val AIRPORT = "MAD"  // Código IATA del aeropuerto
```

### Auto-refresco periódico
Descomenta en `MainActivity.kt` e importa `WorkManager` para añadir refresco automático cada N minutos.

---

## 📄 Licencia

Proyecto de demostración educativa. Los datos mostrados son propiedad de AENA SME, S.A.
