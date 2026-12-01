# Vite App

Arranque de una aplicación con [Vite](https://vite.dev), React y TypeScript. La carpeta del proyecto está pensada para vivir en **Documents** (en el Explorador de Windows aparece como Documentos).

Para trabajar en local hacen falta tres cosas: Node.js, npm y el servidor de desarrollo de Vite. npm se instala junto con Node.js.

## 1. Instalar Node.js y npm

Comprueba si ya están instalados. Abre una terminal y ejecuta:

```bash
node -v
npm -v
```

Si los dos comandos imprimen un número de versión (por ejemplo `v22.23.4` y `10.9.9`), pasa al paso 2. Vite 8 necesita Node.js 20.19 o superior, o Node.js 22.12 o superior. La opción más simple es el instalador **LTS** de [nodejs.org](https://nodejs.org).

### Windows

1. Abre PowerShell.
2. Instala la versión LTS, que incluye npm:

```powershell
winget install OpenJS.NodeJS.LTS
```

3. Cierra PowerShell y ábrelo de nuevo, para que recoja el `PATH`.
4. Comprueba la instalación:

```powershell
node -v
npm -v
```

Si `winget` no existe, descarga el instalador LTS de Windows en [nodejs.org](https://nodejs.org), ejecútalo y acepta la opción de añadir Node.js al PATH. Ese instalador deja listos `node` y `npm`.

### macOS

Opción A, instalador:

1. Entra en [nodejs.org](https://nodejs.org).
2. Descarga el instalador LTS para macOS.
3. Ábrelo y completa el asistente.
4. Abre Terminal y comprueba:

```bash
node -v
npm -v
```

Opción B, Homebrew:

```bash
brew install node
node -v
npm -v
```

### Linux

[nvm](https://github.com/nvm-sh/nvm) instala Node.js y npm en tu usuario, sin mezclarlos con los paquetes del sistema:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
```

Cierra la terminal, ábrela otra vez y ejecuta:

```bash
nvm install --lts
node -v
npm -v
```

En Ubuntu y Debian, `node` y `npm` a veces van en paquetes distintos. Si `node -v` funciona y `npm` no se encuentra:

```bash
sudo apt update
sudo apt install -y npm
npm -v
```

Ese `npm` de apt suele ir por detrás de Node. Para este proyecto es preferible nvm o el instalador de nodejs.org.

## 2. Crear la carpeta en Documents

### Clonar el repositorio

macOS y Linux. Sustituye `URL_HTTPS` por la dirección del repositorio (la que termina en `.git`):

```bash
mkdir -p ~/Documents
cd ~/Documents
git clone URL_HTTPS vite-app
cd vite-app
```

Windows (PowerShell):

```powershell
cd $env:USERPROFILE\Documents
git clone URL_HTTPS vite-app
cd vite-app
```

Eso crea `Documents/vite-app` (en Windows, `C:\Users\<tu-usuario>\Documents\vite-app`).

### Si ya tienes la carpeta del proyecto

Entra en ella. En macOS y Linux:

```bash
cd ~/Documents/vite-app
```

En Windows:

```powershell
cd $env:USERPROFILE\Documents\vite-app
```

## 3. Instalar las dependencias con npm

Desde la carpeta del proyecto:

```bash
npm install
```

npm lee `package.json`, descarga Vite, React y TypeScript, y los guarda en `node_modules`. Hay que repetirlo cuando cambien las dependencias, no cada vez que arranques el servidor.

## 4. Arrancar el servidor de desarrollo

```bash
npm run dev
```

Vite compila la aplicación y deja un servidor en marcha. En la terminal aparece una dirección local, normalmente:

```text
http://localhost:5173
```

Ábrela en el navegador. Si editas `src/App.tsx` y guardas, la página se actualiza sola.

Para parar el servidor, vuelve a la terminal y pulsa `Ctrl+C`.

Si el puerto 5173 ya está ocupado, elige otro:

```bash
npm run dev -- --port 5281
```

La dirección pasa a ser `http://localhost:5281`.

## Otros comandos

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | Arranca el servidor de desarrollo |
| `npm run build` | Genera la versión de producción en `dist` |
| `npm run preview` | Sirve la carpeta `dist` en local |
| `npm run lint` | Ejecuta el linter (oxlint) |

`npm run preview` solo tiene sentido después de `npm run build`.
