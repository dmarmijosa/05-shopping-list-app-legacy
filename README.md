# Shopping List App (legacy)

![Ionic](https://img.shields.io/badge/Ionic-8-3880FF?logo=ionic&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-19-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-7-119EFF?logo=capacitor&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

Aplicación de práctica para gestionar una lista de compras: creación, búsqueda, marcado de productos pendientes/completados, eliminación y tema visual. El servicio de elementos utiliza SQLite a través de Capacitor; incluye inicialización web y datos de partida en `src/assets/db/db.json`.

## Desarrollo local

```bash
npm ci
npm run copysqlwasm
npm start
```

El script `copysqlwasm` prepara el recurso WebAssembly que usa SQLite en la web. `npm run build` compila el proyecto. No se ha comprobado aquí una compilación nativa ni el funcionamiento en dispositivos.
