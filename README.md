# arrowsf7.github.io-lachicaneria
//Cómo ver la animación completa (imagen y audio)
Se repite en bucle cada 21 segundos. Se detiene con Ctrl+C. La ventana debe tener al menos 50
columnas y 37 líneas. En los ejemplos, los archivos están en la carpeta Descargas.
1. Windows con PowerShell (sin instalar nada)
Usa el archivo .ps1. Abre PowerShell desde el menú Inicio y ejecuta:
cd $HOME\Downloads
powershell -ExecutionPolicy Bypass -File .\lafoto-elvideo-lachicaneria.ps1
La opción Bypass permite ejecutar el script solo esta vez. Úsala únicamente con archivos de una
fuente en la que confíes.
2. Windows con CMD (sin instalar nada)
Guarda el .cmd y el .ps1 en la misma carpeta (el .cmd llama al .ps1). Abre CMD y ejecuta:
cd %USERPROFILE%\Downloads
lafoto-elvideo-lachicaneria.cmd
3. Ubuntu, Debian o WSL
Usa el archivo .sh. Instala el reproductor una sola vez y ejecuta:
sudo apt update
sudo apt install ffmpeg
cd ~/Downloads
bash lafoto-elvideo-lachicaneria.sh
En WSL, las descargas de Windows están en /mnt/c/Users/TU_USUARIO/Downloads.
4. macOS
Si ya tienes Homebrew (se instala siguiendo las instrucciones de brew.sh):
brew install ffmpeg
cd ~/Downloads
bash lafoto-elvideo-lachicaneria.sh
Si algo falla
Falta ffplay: instala ffmpeg (pasos 3 o 4).
WSL sin sonido: no uses su ni sudo su y ejecuta esto antes del script:
unset XDG_RUNTIME_DIR
export PULSE_SERVER=unix:/mnt/wslg/PulseServer
export SDL_AUDIODRIVER=pulseaudio
Error $'\r' en Linux:
sed -i 's/\r$//' lafoto-elvideo-lachicaneria.sh
Imagen cortada o que salta: agranda la ventana o reduce el tamaño de la letra.
Créditos y uso
Música: "Es válido", Calibre Orquesta (fragmento 3:05 a 3:26). La silueta está calcada de un video
de baile de terceros. No publiques estos archivos sin permiso de los titulare//
———————————————————————————————-
La foto el video la chicaneria
Copyright (c) 2026 fernando figueroa ortega. Todos los derechos reservados.

Este código se publica solo para su consulta. No se permite
copiarlo, modificarlo, distribuirlo ni usarlo sin permiso
escrito del autor, salvo lo que permitan la ley y los Términos
de Servicio de GitHub.


