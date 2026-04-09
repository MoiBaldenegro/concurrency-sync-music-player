# 🚀 Sync-Stack Tracking (45 Pasos a Producción)

**Proyecto:** Sync-Stack Tracking  
**Objetivo:** Guía completa de 45 pasos para llevar la aplicación Electron + Realm Sync a producción.  
**Estado actual:** En progreso  
**Fecha de inicio:** [Inserta la fecha]  
**Última actualización:** [Inserta la fecha]

---

## 🏗️ Bloque 1: Arquitectura & IPC Bridge (Pasos 1-9)

- [ ] **01. Init & Tools**: Scaffolding con electron-vite, TypeScript y aliases de paths (`@main`, `@renderer`, `@shared`).

- [ ] **02. Types Core**: Definir `IpcResult<T>` y `TaskInterface` en la capa compartida `@shared`.

- [ ] **03. Security Layer**: Configurar `BrowserWindow` con `contextIsolation: true` y `sandbox: true`.

- [ ] **04. Context Bridge**: Exponer `tasksAPI` en el preload con contratos claramente definidos.

- [ ] **05. Result Pattern**: Implementar el wrapper de respuesta en el proceso Main para capturar excepciones de Node/Realm.

- [ ] **06. Global Registry**: Crear el sistema de registro de handlers IPC dinámico.

- [ ] **07. Splash Screen**: Implementar ventana de carga que espera la señal `db-ready`.

- [ ] **08. Logger Service**: Implementar rotación de logs local para auditoría de transacciones.

- [ ] **09. Error Boundary**: Configurar el catch global en React para errores de infraestructura IPC.

---

## ☁️ Bloque 2: Realm & Sync Engine (Pasos 10-18)

- [ ] **10. Atlas Cluster**: Provisión de MongoDB Atlas y configuración de la IP Access List.

- [ ] **11. App Services**: Inicializar la App de Realm y enlazarla al cluster.

- [ ] **12. Flexible Sync**: Definir los permisos de lectura/escritura y activar el Sync.

- [ ] **13. Auth Logic**: Implementar login anónimo/credenciales en `AuthService.ts`.

- [ ] **14. Realm Provider**: Crear el singleton que gestiona la instancia de Realm abierta.

- [ ] **15. Sync Subs**: Definir y esperar las suscripciones iniciales para el primer renderizado.

- [ ] **16. Connection Handler**: Listener de estado de red nativo de Realm (`addConnectionNotification`).

- [ ] **17. Client Reset**: Implementar política de recuperación (`DiscardLocal` o `Manual`) para resets de Atlas.

- [ ] **18. Compensating Write**: Lógica para revertir cambios en la UI si el servidor rechaza una mutación.

---

## 💾 Bloque 3: Data Layer & Real-time (Pasos 19-27)

- [ ] **19. Task Schema**: Implementar el modelo de Realm con índices en campos de búsqueda.

- [ ] **20. CRUD Repo**: Implementar `TaskRepository` con métodos write transaccionales.

- [ ] **21. Serialization**: Crear el transformador de `Realm.Object` a PlainObject para cruzar el IPC.

- [ ] **22. Local Change Listener**: Suscribirse a cambios de la colección en el proceso Main.

- [ ] **23. Push Protocol**: Implementar el envío de eventos vía `webContents.send` cuando la DB cambie.

- [ ] **24. Soft Delete**: Implementar lógica de flag `isDeleted` para evitar "orphan objects" en otros nodos.

- [ ] **25. Partial Sync**: Optimizar suscripciones para descargar solo tareas activas (últimos 30 días).

- [ ] **26. Conflict Audit**: Guardar `lastModifiedBy` para trazar quién hizo el último merge.

- [ ] **27. Compaction**: Configurar la compactación del archivo `.realm` al cerrar para ahorrar espacio en disco.

---

## ⚛️ Bloque 4: Renderer & UX Reactiva (Pasos 28-36)

- [ ] **28. Global Store**: Inicializar Zustand/Redux con la hidratación inicial desde el IPC.

- [ ] **29. Event Bridge Hook**: Hook personalizado para escuchar el stream de cambios del proceso Main.

- [ ] **30. Virtual List**: Implementar `react-window` para renderizar la lista sin lag de memoria.

- [ ] **31. Optimistic Update**: Implementar mutaciones inmediatas en el Store antes del `invoke`.

- [ ] **32. Sync Status UI**: Componente visual que refleja si hay cambios pendientes de subir.

- [ ] **33. Conflict Toasts**: Sistema de notificaciones ante colisiones de datos detectadas.

- [ ] **34. Offline State**: Bloqueo de ciertas acciones si el `SyncService` reporta desconexión crítica.

- [ ] **35. Keyboard Shortcuts**: Registro de mousetrap o atajos nativos para navegación rápida.

- [ ] **36. Performance Audit**: Uso de `React.memo` para evitar re-renders masivos al recibir sync.

---

## 🛠️ Bloque 5: Hardening & Release (Pasos 37-45)

- [ ] **37. CSP Policy**: Configurar Content Security Policy estricta en el `index.html`.

- [ ] **38. Multi-Device Test**: Simular 10 clientes con scripts de inserción masiva.

- [ ] **39. Latency Test**: Simular redes 3G/Edge para validar la robustez del Sync.

- [ ] **40. Resource Clean**: Limpieza de listeners de IPC al desmontar componentes.

- [ ] **41. Builder Config**: Configurar `electron-builder` con NSIS (Windows) y DMG (macOS).

- [ ] **42. Code Signing**: Firmar el ejecutable para evitar bloqueos de SmartScreen/Gatekeeper.

- [ ] **43. Auto-Updater**: Configurar `electron-updater` con un canal de GitHub Releases.

- [ ] **44. CI/CD Pipeline**: GitHub Action para compilar y subir binarios automáticamente.

- [ ] **45. Final Audit**: Revisión de fugas de memoria y cierre correcto de procesos de Realm.

---

## 📋 Instrucciones de Uso

1. Copia este contenido en un archivo llamado `sync-stack-tracking.md`
2. Marca las tareas como completadas cambiando `[ ]` por `[x]`
3. Actualiza la sección **Última actualización** cada vez que avances
4. Puedes agregar notas debajo de cada paso si lo necesitas:

   Ejemplo:
   ```markdown
   - [x] **01. Init & Tools**  
     *Notas:* Scaffolding creado correctamente con electron-vite + TS. Paths configurados.