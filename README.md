# pauls · sistema de pedidos

App web para gestión de pedidos, inventario y clientes de pauls handmade.

## Deploy rápido en Vercel

### Opción 1 — GitHub + Vercel (recomendado)

1. Sube esta carpeta a un repo en GitHub:
   ```
   git init
   git add .
   git commit -m "pauls app inicial"
   git remote add origin https://github.com/TU_USUARIO/pauls-app.git
   git push -u origin main
   ```

2. Ve a [vercel.com](https://vercel.com) → **New Project** → importa tu repo de GitHub.

3. Vercel detecta automáticamente que es un sitio estático.  
   Haz clic en **Deploy** — listo en menos de 1 minuto.

4. Comparte la URL (ej. `pauls-app.vercel.app`) con tu novia.

### Opción 2 — Vercel CLI directo

```bash
npm i -g vercel
cd pauls-app
vercel
```

---

## Instalación como app en iPhone / iPad

1. Abre la URL de Vercel en **Safari** (importante: Safari, no Chrome)
2. Toca el ícono de compartir ⬆️
3. Selecciona **"Agregar a pantalla de inicio"**
4. Ponle nombre: **pauls**
5. ¡Listo! Aparece como app nativa con ícono en el home

---

## Integración con Calendario (iOS)

1. Abre cualquier pedido en la pestaña **Pedidos**
2. Toca el ícono 📅 (calendario con +)
3. Se descarga un archivo `.ics`
4. iOS lo abre automáticamente en la app **Calendario**
5. Toca **"Agregar"** — el evento queda guardado con todos los detalles

---

## Funcionalidades

- ✅ Dashboard con métricas en tiempo real
- ✅ Gestión completa de pedidos (nuevo, editar, eliminar)
- ✅ Registro de anticipos y pagos parciales
- ✅ Filtros por estado (pendiente, anticipo, entregado, retrasado)
- ✅ Inventario de prendas con alertas de stock
- ✅ Lista automática de compras necesarias
- ✅ Directorio de clientes con saldo pendiente
- ✅ Exportar a calendario iOS/Android (.ics)
- ✅ Comprobante imprimible por pedido
- ✅ Exportar todos los pedidos a CSV (Excel)
- ✅ Buscador por cliente, diseño, producto
- ✅ Botón de WhatsApp directo al cliente
- ✅ Modo app instalable en pantalla de inicio (PWA)
- ✅ Datos guardados localmente en el dispositivo

---

## Archivos

```
pauls-app/
├── index.html    ← toda la app (un solo archivo)
└── vercel.json   ← configuración de deploy
```
