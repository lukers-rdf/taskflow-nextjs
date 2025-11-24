# ⚡ INSTALACIÓN RÁPIDA - TaskFlow Next.js

## 📥 DESCARGAR

**[taskflow-nextjs-complete.tar.gz](computer:///mnt/user-data/outputs/taskflow-nextjs-complete.tar.gz)** (21 KB)

---

## 🚀 INSTALACIÓN EN 5 PASOS (10 minutos)

### 1. Descomprimir (30 segundos)

```bash
tar -xzf taskflow-nextjs-complete.tar.gz
cd taskflow-nextjs
```

### 2. Instalar Dependencias (3 minutos)

```bash
npm install
```

Espera a que termine...

### 3. Crear Proyecto Firebase (3 minutos)

1. Ve a https://console.firebase.google.com
2. Click "Agregar proyecto"
3. Nombre: "TaskFlow"
4. Habilita **Authentication** → Email/Password
5. Crea **Firestore Database** → Modo prueba
6. Ve a **Configuración** → Copia las credenciales

### 4. Variables de Entorno (1 minuto)

Crea archivo `.env.local` en la raíz:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=AIzaSy...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=taskflow-xxx.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=taskflow-xxx
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=taskflow-xxx.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=123456789
NEXT_PUBLIC_FIREBASE_APP_ID=1:123456789:web:xxx
NEXT_PUBLIC_JEFE_SECRET_CODE=admin2024
```

### 5. Iniciar (30 segundos)

```bash
npm run dev
```

**Abre:** http://localhost:3000

---

## ✅ VERIFICAR QUE FUNCIONA

1. Abre http://localhost:3000
2. Crea una cuenta (Trabajador o Jefe)
3. ✅ Deberías ver la pantalla de tareas

---

## 🔥 CONFIGURAR FIRESTORE RULES

En Firebase Console → Firestore → Rules → **Pega esto:**

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Click **Publicar**

---

## 🎯 LISTO!

Ya tienes TaskFlow funcionando con:

- ✅ Login/Register
- ✅ Vista Kanban de tareas
- ✅ Real-time updates
- ✅ TypeScript
- ✅ Firebase

---

## 🆘 PROBLEMAS?

### Error: Module not found

```bash
rm -rf node_modules
npm install
```

### Error: Firebase not configured

Verifica `.env.local` y reinicia:

```bash
npm run dev
```

### Puerto 3000 ocupado

```bash
npm run dev -- -p 3001
```

Abre http://localhost:3001

---

## 📚 MÁS INFO

- **[RESUMEN_COMPLETO.md](computer:///mnt/user-data/outputs/RESUMEN_TASKFLOW_NEXTJS_COMPLETO.md)** - Todo el proyecto
- **[ESTADO_FINAL.md]** - Estado 100% completo
- **[GUIA_COMPLETA.md]** - Guía detallada

---

**¡Listo en 10 minutos!** 🚀
