# STM32F4Discovery Board

Comentarios sobre como instalar y configurar un entorno de desarrollo para programar esta placa usando el ide CoIDE
Vamos a necesitar el siguiente software:

* Placa STM32F4 Discovery
* Windows 10
* CoIde
* ARM Toolchain
* ST-Link

## Pasos a seguir para la instalación

### 1. Instalamos el Toolchain de ARM

Descargar el instalador desde: https://launchpad.net/gcc-arm-embedded/

El instalador se llama: gcc-arm-none-eabi-5_4-2016q2-20160622-win32.exe

### 2. Descargar CoIDE

Descargar CoIDE desde: http://www.coocox.org/software/coide.php e instalarlo. Por algún motivo la página te hace desacargar una versión beta por default que anda muy mal. Descargar la versión release que funciona que es la 1.7.8

### 3. Instalar el software ST-Link

Descargar el software ST-Link e instalarlo. Para bajarlo hay que registrarse en la página de ST

### 4. Armar un proyecto y configurarlo para poder compilar

Hay que crear un proyecto nuevo en CoIDE y seleccionar el chip STM32F407VG. Luego seleccionar los componentes:

* cmsis_core
* STM32F407xx_cmsisboot

Al hacer esto te instala ademas un componente que se llama XX_driver. En mi caso tuve que desinstalarlo por que sino no saltaban errores de compilación.

Luego de hacer todo esto debería compilar bien.

### 5. Configurar el linker

Para poder debugguear es necesario que el ide puede comunicarse con la placa. Un primer paso es probar que el software ST-Link pueda conectarse sin problemas. Además podemos probar bajar el programa que compilamos en el paso anterior.

Si todo eso funciona, el siguiente paso es que el IDE pueda hacerlo. En mi caso tuve problemas para hacer esto y el ide me tiraba errores de conexión. Esto lo solucioné actualizando el firmware del debugger de la placa.

Para actualizar el firmware del debugger hay que hacerlo desde ST-Link. Luego verificar que el IDE se esté conectando con los mismos parámetros (1Mhz, SWD, ST-Link)


