

<h1 align="center">
  Plantilla Base React Moderna para Overwolf
</h1>
<p align="center">
  
  <a href="https://github.com/AlbericoD/overwolf-modern-react-boilerplate/blob/master/LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="OMRB se distribuye bajo la licencia MIT." />
  </a>
  <a href="#contribution">
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="¡PRs bienvenidos!" />
  </a>
   <a href="https://github.com/AlbericoD/overwolf-modern-react-boilerplate/actions/workflows/ci.yml">
    <img src="https://github.com/AlbericoD/overwolf-modern-react-boilerplate/actions/workflows/ci.yml/badge.svg?branch=master" alt="Publicar Paquete NPM" />
  </a>
</p>

<h3 align="center">
  <a href="#-inicio-rpido">Inicio rápido</a>
  <span> · </span>
  <a href="#-estructura-del-proyecto---carpeta-por-caracterstica">Estructura del proyecto</a>
  <span> · </span>
  <a href="https://www.npmjs.com/package/overwolf-hooks">Custom Hooks de Overwolf</a>
  <span> · </span>
  <a href="#-depuracin-remota">Depuración remota</a>
  <span> · </span>
  <a href="https://github.com/AlbericoD/overwolf-modern-react-boilerplate/blob/master/CONTRIBUTING.md">Contribución</a>
  <span> · </span>
</h3>

> Esta es la plantilla oficial [Overwolf Modern React Boilerplate](https://github.com/AlbericoD/overwolf-modern-react-boilerplate) para [Create React App](https://github.com/facebook/create-react-app).

> OMRB es una plantilla base gratuita y de código abierto con opiniones propias basada en React que ayuda a los desarrolladores a crear aplicaciones Overwolf rápidas, modulares y modernas.

### Tecnología

<h4 align="center">
  <a href="https://reactjs.org/">React JS</a>
  <span> · </span>
  <a href="https://redux-toolkit.js.org/">Redux ToolKit</a>
  <span> · </span>
  <a href="https://www.i18next.com/">I18next</a>
  <span> · </span>
  <a href="https://github.com/reduxjs/redux-devtools">Redux Devtools - Remoto</a>
   <span> · </span>
  <a href="https://overwolf.github.io/">API de Overwolf</a>
</h4>

- **Usa un Stack Moderno para Cada Aplicación.** Crea un flujo de trabajo uniforme para ti y tu equipo sin ejectar el código de Create React App.

- **Internacionalización.** Soporte para múltiples idiomas sin tener que cambiar el código.

- **Rendimiento Integrado.** Custom hooks con funciones y variables memoizadas para usos comunes en el desarrollo de Overwolf.

- **Compilación.** Carpetas y estructura listas para usar en la tienda de Overwolf.

- **CI/CD** desarrollo continuo, pruebas continuas, integración continua, despliegue continuo.

---

## 🚀 Inicio rápido

### Requisitos previos

- Instala [Node.js](https://nodejs.org)
- Instala [npm](https://www.npmjs.com/)

Para usar esta plantilla, añade `--template overwolf-typescript-redux` al crear una nueva aplicación.

Por ejemplo:

```sh
npx create-react-app my-app --template overwolf-typescript-redux

# o

yarn create react-app my-app --template overwolf-typescript-redux
```

Para más información, consulta:

- [Getting Started](https://create-react-app.dev/docs/getting-started) – Cómo crear una nueva aplicación.
- [User Guide](https://create-react-app.dev) – Cómo desarrollar aplicaciones iniciadas con Create React App.

## 📸 Capturas de pantalla

> en esta versión el proyecto está configurado y listo para probar con el juego Hearthstone, puedes usar la plantilla, compilar y probar sin modificar nada para entender el flujo de desarrollo.

#### Ventana de Escritorio

![Desktop Window](./doc/desktop-1.png)

#### Ventana InGame - 1

![Ingame Window 1](./doc/ingame-1.png)

#### Ventana InGame - 2

![Ingame Window 2](./doc/ingame-2.png)

## 💼 Estructura del proyecto - Carpeta por Característica (Feature Folder).

La organización por tipo de archivo solo funciona en proyectos a pequeña escala. La organización por característica es superior en la mayoría de los casos, es mejor debido a su escalabilidad, destaca por su alta modularidad y cohesión. Nos permite manejar el alcance de los componentes.

```text
.
|--- public
|---- # archivos esenciales para la tienda de Overwolf
|--- src
|    |--- app/
|    |----# componentes globales y compartidos
|    |----lib/
|    |----# funciones globales y compartidas
|    |--- components/
|    |----# componentes que no forman parte de la regla de negocio de la aplicación y pueden reutilizarse en otras características
|    |--- features/
|    |----# características que forman parte de la regla de negocio de la aplicación y pueden reutilizarse en otras características
|    |--- screens/
|    |----# pantallas que forman parte de cada punto de entrada de la aplicación desde el manifiesto de Overwolf
|    |--- locales/
|    |-----------de/**/*.json
|    |-----------de/index.ts
|    |-----------en/**/*.json
|    |-----------en/index.ts
|    |-----------es/**/*.json
|    |-----------es/index.ts
|    |-----------fr/**/*.json
|    |-----------fr/index.ts
|    |-----------it/**/*.json
|    |-----------it/index.ts
|    |-----------ko/**/*.json
|    |-----------ko/index.ts
|    |-----------pl/**/*.json
|    |-----------pl/index.ts
|    |-----------pt/**/*.json
|    |-----------pt/index.ts
|    |-----------ru/**/*.json
|    |-----------ru/index.ts
|    |-----------tr/**/*.json
|    |-----------tr/index.ts
|    |-----------index.ts
|    |--- index.tsx
|    |--- overwolf.dev.mock.ts
|    |--- react-app-env.d.ts
|    |--- setupTests.ts
|--- .gitignore
|--- LICENSE
|--- README.md
|--- package-lock.json
|--- package.json
|--- tsconfig.json
.
```

## 🐛 Depuración Remota de Redux.

En Overwolf no es posible instalar extensiones para depurar el código, por lo que la alternativa es usar algo remoto para depurar un código inyectado.

1. **Instalar la herramienta.**

- Instala [Redux DevTools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl)
  en un navegador común.

2. **Configuración**

- si la instalación es correcta, debería aparecer un ícono de Redux DevTools en la barra de herramientas de tu navegador.
- haz clic en el ícono y elige **"Open remote devTools"**
- haz clic en la opción de configuración y deja el hostname llamado **"localhost"** y el puerto **8081**.

3. **Ejecutar el Servidor Intermediario (Bridge)**

- ejecuta el servidor que conecta Redux remoto con la aplicación de Overwolf.
  ```shell
  cd overwolf-modern-react-boilerplate
  npm run start-remote-server
  ```

4. **Iniciar la depuración**
   > cada vez que quieras depurar tu app en la tienda, recuerda usar las **remote redux dev tools** + **el servidor puente**

## 📦 Compilación/Creación de paquete para la tienda de Overwolf.

necesitas crear una versión optimizada de tu código y la estructura correcta antes de enviarla a la tienda de Overwolf.
[Documentación de Overwolf: Cómo enviar una app](https://overwolf.github.io/docs/start/submit-your-app-to-the-store#how-to-submit-an-app)

1. **Compilar**

   ```shell
   #Cambiar al directorio
   cd overwolf-modern-react-boilerplate
   npm run build:overwolf
   ```

2. **Editar Changelog**

   > Para facilitar a los usuarios, colaboradores y al equipo de Overwolf ver exactamente qué cambios notables se han realizado entre cada lanzamiento (o versión) del proyecto.

3. **Enviar .zip** (si es la primera vez que envías la app, necesitas enviar el archivo .zip al equipo de Overwolf, para que puedan crear la app en la tienda)

- el código generado se encuentra en `|--- build/**/.**`
- Empaqueta todas las carpetas de **build/** en un .zip _(el comando anterior ya hace esto por ti)_
- simplemente envía tu código .zip al equipo de pruebas de Overwolf. _(package.vx.x.x.zip)_

```shell
$ vi project-root/CHANGELOG.md
```

## 📦 🔃 🛎️ CI/CD

> a lo largo del ciclo de desarrollo, probar o lanzar pequeñas actualizaciones puede volverse un poco tedioso, por lo que también hay una configuración de GitHub Actions al generar un nuevo proyecto. En realidad, no necesitas realizar pasos adicionales si usas GitHub, esto significa que cada vez que agregues código válido a la rama principal, una acción automática de GitHub realizará todos los pasos de compilación y empaquetado automáticamente.

Acerca de [ CI/CD File.yml](https://raw.githubusercontent.com/AlbericoD/overwolf-modern-react-boilerplate/master/template/.github/workflows/overwolf-opk.yml)

## Configurar GitHub Actions con secretos y variables de entorno

### variables

| Nombre                | Descripción         | tipo   |
| ------------------- | ------------------- | ------ |
| PRE_RELEASE_CHANNEL | id del canal de Overwolf | número |

> Nota: IDs de Canal de Prueba desde overwolf-cli
> Varios comandos funcionan con canales de prueba. Si bien planeamos aceptar el nombre del canal, por ahora, esperamos recibir el ID del canal como argumento. Puedes encontrar el ID del canal en la URL de la página del canal en la Dev Console.

### secretos

| Nombre           | Descripción          | tipo   |
| -------------- | -------------------- | ------ |
| OW_CLI_EMAIL   | email de desarrollador de Overwolf | string |
| OW_CLI_API_KEY | clave API de desarrollador de Overwolf | string |

> Consulta algunas capturas de pantalla de cómo se ven las GitHub Actions:

![label](./doc/ci-1.png)

![label](./doc/ci-2.png)

![label](./doc/ci-3.png)

### Comandos

> Los siguientes comandos están disponibles en tu proyecto:

| Comando                       | Descripción                                                                   |
| ----------------------------- | ----------------------------------------------------------------------------- |
| `npm run start`               | Inicia el servidor de desarrollo.                                                |
| `npm run build`               | Empaqueta la app en archivos estáticos para producción.                             |
| `npm run test`                | Inicia el ejecutor de pruebas.                                                       |
| `npm run start-remote-server` | Inicia el servidor que conecta Redux remoto con la aplicación de Overwolf. |
| `npm run build:overwolf`      | Empaqueta la app en archivos estáticos para producción.                             |
| `npm run lint`                | Ejecuta el linter.                                                              |
| `npm run format`              | Ejecuta el formateador de código.                                                      |
| `npm run pre-build`           | Ejecuta el script pre-build.                                                    |
| `npm run post-build`          | Ejecuta el script post-build.                                                   |
| `npm run package-overwolf`    | Ejecuta el script package-overwolf.                                             |

## 🤝 Contribuir

¡Las contribuciones, reportes de errores y solicitudes de características son bienvenidos!

## Proyectos que usan OMRB

> Si estás usando OMRB en tu proyecto, ¡házmelo saber! Con gusto lo listaré aquí.

- [Fortmapp](https://www.overwolf.com/app/Alberico_Dias_Barreto_Filho-Fortmapp)

  > Un mapa para Fortnite Battle Royale.
  > ![ForFortmapptm preview](./doc/projects/fortmapp.png)

- [Economy Tool](https://www.overwolf.com/app/Alberico_Dias_Barreto_Filho-Economy_Tool)

  > Una herramienta para ayudarte a gestionar la economía en CS2.
  > ![Economy Tool preview](./doc/projects/economy-tool.png)
