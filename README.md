# 🚛 LogiTrack — Demo de Tracking de Envíos en Tiempo Real

Plataforma web de seguimiento de envíos por código. El cliente entra con un código único y ve su camión en el mapa en tiempo real, sus paquetes y el estado del viaje.

## 🚀 Inicio rápido (demo local)

### 1. Instalar dependencias
```bash
cd tracking-app
npm install
```

### 2. Levantar el simulador GPS (en una terminal)
```bash
npm run simulator
```
Esto mueve los camiones ficticios por sus rutas en tiempo real.

### 3. Levantar la web (en otra terminal)
```bash
npm run dev
```
Abre http://localhost:3000 en tu navegador.

### 4. Probar con códigos de demo
En la pantalla de entrada, escribe uno de estos códigos:
- `ENV-7K3X9P` — Jeremías David Carabajal (Recreo, Catamarca)
- `ENV-5R9T3K` — Cliente (Rosario, Santa Fe)
- `ENV-6Z3W8Q` — Jose Alberto Placidi (Zavalla, Santa Fe)
- `ENV-4N7C2J` — Pablo Siaccaluga (Neuquén capital)

Verás el camión moverse en el mapa, la barra de estados cambiar, y los paquetes actualizarse en tiempo real.

## 🎯 Cómo funciona

1. El **simulador GPS** (`scripts/simulator.js`) actualiza las posiciones de los camiones en `data/trips.json` cada 3 segundos.
2. La **API** (`/api/tracking/[code]`) lee ese archivo y devuelve los datos del viaje.
3. El **frontend** hace polling cada 3 segundos y actualiza el mapa, la barra de estados y la lista de paquetes.

## 🗺️ Barra de estados del viaje

La barra superior muestra 4 estados que se van completando:
1. 🏙️ **El repartidor llegó a tu ciudad** — el paquete está en la ciudad de entrega
2. 📦 **Entregando** — el repartidor está en ruta
3. 🚚 **Ya casi es tuyo** — el camión está cerca del destino
4. ✅ **¡Llegó!** — el paquete ha sido entregado

## ☁️ Desplegar en Vercel

1. Sube el proyecto a GitHub
2. Conecta el repo en [vercel.com](https://vercel.com)
3. Deploy — Vercel detecta Next.js automáticamente
4. Para producción real, reemplaza `data/trips.json` por una base de datos (Vercel KV recomendado) y el simulador por tu API de GPS real

## 📁 Estructura

```
tracking-app/
├── app/
│   ├── page.js                    # Pantalla de entrada de código
│   ├── track/[code]/page.js       # Panel del cliente
│   ├── api/
│   │   ├── validate/route.js      # Valida el código
│   │   └── tracking/[code]/route.js  # Devuelve datos del viaje
│   ├── layout.js
│   └── globals.css
├── components/
│   ├── Header.jsx                 # Header con branding
│   ├── StatusSteps.jsx            # Barra de 4 estados
│   ├── ClientMap.jsx              # Mapa con Leaflet
│   ├── PackageList.jsx            # Lista de paquetes
│   └── TripProgress.jsx           # Barra de progreso + ETA
├── lib/
│   └── db.js                      # Lógica de datos y cálculos
├── scripts/
│   └── simulator.js                # Simulador GPS ficticio
├── data/
│   └── trips.json                 # Datos de los viajes
└── public/
    └── logo.svg
```

## 🎨 Personalización

- **Branding**: cambia el logo y nombre "LogiTrack" en `app/layout.js`, `app/page.js` y `components/Header.jsx`
- **Colores**: edita la paleta `brand` en `tailwind.config.js`
- **Ciudad**: cambia las coordenadas en `data/trips.json` (actualmente Madrid)
- **Velocidad del simulador**: ajusta `SPEED_FACTOR` en `scripts/simulator.js`
