# Guía — Manjaro Linux en ASUS TUF A15 AMD

Esta es la guía operativa para preparar, instalar, configurar, proteger y recuperar **Manjaro Linux** en el siguiente equipo:

| Componente       | Información                                                     |
| :--------------- | :-------------------------------------------------------------- |
| Equipo           | ASUS TUF A15 AMD                                                |
| CPU              | AMD Ryzen 7 170; 8 núcleos y 16 hilos; entre 3,2 GHz y 4,75 GHz |
| GPU              | NVIDIA GeForce RTX 3050 Laptop GPU, 4 GB GDDR6                  |
| GPU integrada    | AMD Radeon integrada                                            |
| RAM              | 16 GB DDR5-4800                                                 |
| SSD              | SAMSUNG MZVL8512HFLU-00BTW, NVMe PCIe 4.0, 512 GB               |
| Disco Linux      | `/dev/nvme0n1`                                                  |
| Pantalla         | 15,6 pulgadas, 1920 × 1080, 144 Hz, Adaptive-Sync               |
| USB Ventoy       | `/dev/sdX`; Ventoy crea la tabla y las particiones              |
| Conexión inicial | Wi-Fi o red cableada                                            |

> **Identificación del hardware:** conserva las especificaciones como objetivo, pero confirma el modelo exacto de CPU y el SKU del portátil antes de descargar firmware o controladores específicos. No uses una BIOS de otro SKU de ASUS TUF A15.

```sh
lscpu | grep -E 'Model name|CPU\(s\)'
```

## Objetivo de la instalación

La configuración objetivo es:

- Manjaro KDE.
- Idioma del sistema: **American English (United States) - en_US.UTF-8**.
- Zona horaria: **America/Bogota**.
- Números y fechas en formato colombiano, cuando el instalador y KDE permitan configurarlo por separado.
- Teclado integrado: **Spanish (Latin American) / Default**.
- Teclado externo ANSI: **English (US)**, agregado después de instalar.
- Arranque UEFI.
- Tabla GPT nueva.
- Sistema de archivos Btrfs.
- Swap creada por el particionado automático.
- NVIDIA + AMD configurados por Manjaro mediante el perfil adecuado.
- Firewall UFW activo con entradas bloqueadas por defecto.
- Snapshots locales con Timeshift, solo si la estructura Btrfs los admite.
- Copias externas no forman parte del procedimiento base.
- El procedimiento base **no cifra el SSD**. No solicita una contraseña adicional al arrancar, pero los datos quedan accesibles si alguien obtiene físicamente el disco.

# Fase 1 — Preparación del equipo y del USB

## 1.1 Identificar la memoria USB

Ejecuta este comando y verifica el resultado antes de escribir en la memoria:

```sh
lsblk -o NAME,PATH,SIZE,MODEL,SERIAL,TRAN,FSTYPE,MOUNTPOINTS
```

Confirma:

- El modelo coincide con la memoria que vas a usar.
- El tamaño coincide con la memoria.
- `TRAN` indica `usb`.
- No confundes `/dev/sdX` con una partición como `/dev/sdX1`.
- El SSD interno `/dev/nvme0n1` no es el dispositivo seleccionado.

En los siguientes comandos, sustituye `/dev/sdX` por la ruta real del USB. No copies literalmente la `X`. No borres particiones manualmente: el instalador de Ventoy reemplaza la tabla de particiones y borra todos los datos de ese dispositivo.

## 1.2 Descargar Ventoy

La versión revisada para esta guía es **Ventoy 1.1.19**, publicada el 4 de diciembre de 2026. Comprueba la versión vigente en el [repositorio oficial de lanzamientos](https://github.com/ventoy/Ventoy/releases) antes de repetir el procedimiento en otra fecha.

Guarda la descarga en tu carpeta personal:

```sh
cd "$HOME/Downloads"
```

Descarga el archivo Linux:

```sh
wget -q --show-progress https://github.com/ventoy/Ventoy/releases/download/v1.1.19/ventoy-1.1.19-linux.tar.gz
```

Comprueba que el archivo existe:

```sh
ls -lh ventoy-1.1.19-linux.tar.gz
```

## 1.3 Verificar Ventoy antes de instalarlo

La página oficial de la versión 1.1.19 publica este SHA-256 para el archivo Linux. Verifícalo antes de ejecutar el instalador:

```sh
printf '%s  %s\n' '7eaa775fc5ecaef75ee81b5f0e98c976560db8e1d4032190ea8d70144da1e4a9' 'ventoy-1.1.19-linux.tar.gz' | sha256sum -c -
```

El resultado esperado es `ventoy-1.1.19-linux.tar.gz: OK`. Si aparece `FAILED`, no extraigas ni ejecutes el paquete. Descárgalo nuevamente desde el repositorio oficial y repite la verificación.

La página de lanzamiento consultada publica el SHA-256 del archivo, pero no se presupone que exista una firma GPG separada para este archivo. No inventes un `.asc` ni omitas la validación del hash.

## 1.4 Extraer y comprobar el instalador

Extrae el archivo:

```sh
tar -xzf ventoy-1.1.19-linux.tar.gz
```

Entra en la carpeta extraída:

```sh
cd ventoy-1.1.19
```

Verifica que el instalador existe:

```sh
ls -l Ventoy2Disk.sh
```

## 1.5 Instalar Ventoy en el dispositivo USB

Ventoy debe recibir el **dispositivo completo** `/dev/sdX`, no una partición como `/dev/sdX1`. No necesitas ejecutar `fdisk`, `parted`, `wipefs`, `dd` ni crear particiones a mano.

Antes de continuar, cierra las ventanas del gestor de archivos que tengan abierto el USB y comprueba si alguna partición está montada:

```sh
lsblk -o NAME,PATH,SIZE,MODEL,TRAN,FSTYPE,MOUNTPOINTS /dev/sdX
```

Si una partición del USB muestra un punto de montaje, desmonta cada partición montada usando su ruta exacta. Por ejemplo, ejecuta lo siguiente **solo** si la salida confirma que `/dev/sdX1` está montada:

```sh
sudo umount /dev/sdX1
```

Vuelve a ejecutar `lsblk` y confirma que ninguna partición del USB conserva un punto de montaje. Después instala Ventoy con tabla GPT:

```sh
sudo sh Ventoy2Disk.sh -I -g /dev/sdX
```

Explicación:

- `-i` instala Ventoy en el USB.
- `-g` solicita una tabla de particiones GPT.
- `/dev/sdX` representa el USB completo.
- Ventoy reemplaza la tabla de particiones existente, crea las particiones necesarias y **borra todos los datos del USB**.

Confirma la operación destructiva cuando el instalador lo solicite. No interrumpas el proceso mientras particiona o formatea la memoria.

Espera a que Ventoy termine y vacía las escrituras pendientes:

```sh
sync
```

Expulsa la memoria de forma segura:

```sh
sudo eject /dev/sdX
```

Desconecta y vuelve a conectar el USB. Comprueba las particiones que creó Ventoy:

```sh
lsblk -f /dev/sdX
```

Ventoy normalmente crea una partición de datos grande (habitualmente exFAT) y una partición pequeña para sus archivos de arranque. El orden, los nombres y las etiquetas pueden variar entre versiones. Identifica la partición de datos por su sistema de archivos, tamaño y etiqueta; no asumas que siempre será `/dev/sdX1`.

## 1.6 Montar la partición de datos y crear carpetas

Identifica otra vez la partición de datos:

```sh
lsblk -f /dev/sdX
```

En el siguiente comando, `/dev/sdX1` es solo un ejemplo: reemplázalo por la partición de datos que acabas de identificar. No montes la partición pequeña de arranque de Ventoy.

Crea el punto de montaje:

```sh
sudo mkdir -p /mnt/ventoy
```

Si la partición de datos es exFAT o FAT, móntala asignando el acceso al usuario actual:

```sh
sudo mount -o uid="$(id -u)",gid="$(id -g)" /dev/sdX1 /mnt/ventoy
```

Si el sistema de archivos es distinto, usa las opciones de montaje apropiadas para ese sistema; no fuerces `uid` y `gid` en un sistema de archivos Linux que gestione propietarios Unix.

Explicación:

- `uid="$(id -u)"` asigna la propiedad al usuario actual en sistemas que no almacenan propietarios Unix.
- `gid="$(id -g)"` asigna el grupo actual en esos mismos sistemas.
- `/mnt/ventoy` será el punto de montaje temporal.

Crea toda la estructura con una sola orden:

```sh
mkdir -p /mnt/ventoy/{ISOs/{Linux,Windows},Drivers/{Linux,Windows},Backups,Documents,Projects,Audio,Images,Videos}
```

Verifica toda la estructura:

```sh
ls -la /mnt/ventoy
ls -la /mnt/ventoy/ISOs
```

# Fase 2 — Descargar y verificar Manjaro

## 2.1 Escoger la ISO

Abre Manjaro desde el sitio oficial:

```text
https://manjaro.org/products/download/x86
```

Para esta guía, usa la edición KDE.

Descarga en `Downloads` estos archivos correspondientes a la **misma versión**:

1. La ISO.
2. El archivo SHA-256 o `SHA256SUMS`, si se publica para esa descarga.
3. El archivo de firma `.sig`.

No descargues una ISO diferente a la que describe el checksum y la firma. Lista los archivos reales antes de continuar:

```sh
cd "$HOME/Downloads"
ls -lh
```

### Introducir y validar los nombres de los archivos

Anota los nombres exactos de los tres archivos. Deben corresponder a la misma versión de Manjaro. No inventes nombres ni mezcles archivos de diferentes versiones.

Primero, asegúrate de estar en la carpeta de descargas:

```sh
cd "$HOME/Downloads"
```

Introduce los nombres mediante los siguientes comandos. **Ejecuta cada comando por separado y presiona Enter después de introducir cada nombre.**

**1. Nombre de la ISO:**

```sh
printf 'Nombre exacto de la ISO: '; IFS= read -r ISO
```

**2. Nombre del checksum:**

```sh
printf 'Nombre exacto del checksum (presiona Enter si no existe): '; IFS= read -r CHECKSUM
```

Si no descargaste un archivo de checksum independiente, simplemente presiona Enter y deja la variable vacía.

**3. Nombre de la firma:**

```sh
printf 'Nombre exacto de la firma (.sig o .asc): '; IFS= read -r SIGNATURE
```

### Comprobar que los archivos existen

Una vez introducidos los nombres, ejecuta el siguiente bloque completo:

```sh
ERROR=0

if [[ -z "$ISO" || ! -f "$ISO" ]]; then
    printf 'ERROR: No existe la ISO: %s\n' "$ISO" >&2
    ERROR=1
fi

if [[ -n "$CHECKSUM" && ! -f "$CHECKSUM" ]]; then
    printf 'ERROR: No existe el checksum: %s\n' "$CHECKSUM" >&2
    ERROR=1
fi

if [[ -z "$SIGNATURE" || ! -f "$SIGNATURE" ]]; then
    printf 'ERROR: No existe la firma: %s\n' "$SIGNATURE" >&2
    ERROR=1
fi

if [[ "$ERROR" -eq 0 ]]; then
    printf '\nArchivos comprobados:\n'
    printf 'ISO=%s\n' "$ISO"
    printf 'CHECKSUM=%s\n' "${CHECKSUM:-No publicado}"
    printf 'SIGNATURE=%s\n' "$SIGNATURE"
else
    printf '\nHay archivos faltantes. Revisa los nombres antes de continuar.\n'
fi
```

**Verificación:** la ISO y la firma deben existir. El checksum puede quedar vacío únicamente si Manjaro no publica un archivo independiente para esa descarga.

Si no existe un checksum independiente, omite únicamente la verificación mediante archivo checksum y calcula el hash local para compararlo con el SHA-256 publicado en el canal oficial de Manjaro. No inventes un archivo checksum ni utilices valores de otra versión.

**Importante:** mantén abierta la misma terminal durante todo el procedimiento. Las variables son temporales y se perderán al cerrar la sesión.

## 2.2 Obtener la clave oficial

Descarga el llavero publicado por Manjaro:

```sh
wget -O manjaro.gpg https://gitlab.manjaro.org/packages/core/manjaro-keyring/-/raw/master/manjaro.gpg
```

Importa las claves:

```sh
gpg --import manjaro.gpg
```

Lista las huellas disponibles:

```sh
gpg --fingerprint
```

Compara la huella completa de la clave que firmó la ISO con la publicada por Manjaro en su canal oficial. No aceptes una clave solo porque el nombre contiene “Manjaro”. La guía oficial de Manjaro describe este mismo flujo de importación y verificación.

## 2.3 Verificar el checksum

Calcula el hash local y, si existe un archivo de checksum, compáralo con la entrada exacta de la ISO:

```sh
ACTUAL=$(sha256sum "$ISO" | awk '{print $1}')
printf 'SHA-256 calculado: %s\n' "$ACTUAL"

if [ -n "$CHECKSUM" ]; then
    MATCH=$(grep -F -- "$ISO" "$CHECKSUM" || true)
    if [ -z "$MATCH" ]; then
        printf 'No se encontró la ISO en el archivo de checksum.\n' >&2
        exit 1
    fi
    MATCH_COUNT=$(printf '%s\n' "$MATCH" | wc -l)
    if [ "$MATCH_COUNT" -ne 1 ]; then
        printf 'Hay varias entradas para la ISO; revisa el archivo manualmente.\n' >&2
        exit 1
    fi
    EXPECTED=$(printf '%s\n' "$MATCH" | awk 'NR == 1 {print $1}')
    printf 'SHA-256 publicado:  %s\n' "$EXPECTED"
    if [ "$ACTUAL" != "$EXPECTED" ]; then
        printf 'FAILED: el checksum no coincide.\n' >&2
        exit 1
    fi
    printf 'OK: el checksum coincide.\n'
else
    printf 'Compara este valor con el SHA-256 publicado por Manjaro.\n'
fi
```

Si se encontró más de una coincidencia para el nombre de la ISO, revisa manualmente el archivo y utiliza la línea de la versión exacta. Si los hashes no coinciden, no continúes.

Explicación:

- `sha256sum` calcula el hash SHA-256 real.
- `grep -F` localiza la entrada cuyo nombre corresponde a la ISO y `awk` extrae el hash publicado.
- El bloque compara el hash calculado con el publicado y detiene la ejecución si no coinciden.
- Un checksum publicado por el mismo servidor de descarga ayuda a detectar errores de transferencia, pero por sí solo no autentica el origen; la firma GPG aporta esa verificación de origen.

## 2.4 Verificar la firma GPG

Ejecuta:

```sh
gpg --verify "$SIGNATURE" "$ISO"
```

El resultado debe indicar `Good signature`. Comprueba además que la huella de la clave utilizada corresponde a la clave oficial del servidor de compilación de Manjaro o a la de un desarrollador autorizado.

Si aparece:

- `BAD signature`: el archivo fue alterado o la descarga es incorrecta.
- `No public key`: importa primero el llavero oficial y verifica la huella.
- `Can't check signature`: la clave no está confirmada o falta una clave necesaria.

No copies ni arranques una ISO si falla la firma. Un mensaje `Good signature` sin validar la huella de la clave no es suficiente.

## 2.5 Copiar la ISO al USB

Confirma que `/mnt/ventoy` sigue montado en la partición de datos:

```sh
findmnt /mnt/ventoy
```

Copia la ISO a la carpeta Linux:

```sh
cp -v "$ISO" /mnt/ventoy/ISOs/Linux/
```

Espera a que termine y vacía las escrituras pendientes:

```sh
sync
```

Desmonta el USB:

```sh
sudo umount /mnt/ventoy
```

Expulsa el dispositivo:

```sh
sudo eject /dev/sdX
```

No copies una ISO no verificada.

# Fase 3 — BIOS/UEFI y arranque

## 3.1 Ajustes de firmware

Enciende el ASUS TUF A15 y presiona `Esc` (o la tecla que indique la pantalla) para abrir el menú de arranque. Para entrar a la configuración UEFI/BIOS, usa la tecla indicada en pantalla (en ASUS suele ser `F2`).

### 3.1.1 Estado inicial recomendado

Mantén estos valores sin cambios si el equipo ya arranca correctamente:

| Ajuste                      | Estado inicial                                                                                               |
| :-------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **UEFI**                    | Habilitado                                                                                                   |
| **Legacy/CSM**              | Deshabilitado                                                                                                |
| **Secure Boot**             | Mantener el estado actual durante la identificación inicial; aplicar el criterio de los apartados siguientes |
| **Fast Boot del firmware**  | Deshabilitar temporalmente solo si impide detectar el USB o entrar al menú de arranque                       |
| **TPM**                     | Habilitado                                                                                                   |
| **SVM/AMD-V**               | Habilitado si usarás virtualización o contenedores                                                           |
| **NVMe / VMD / RST / RAID** | Sin cambios                                                                                                  |

No deshabilites varias opciones al mismo tiempo. Si Ventoy no arranca, cambia **una sola opción** y prueba antes de continuar.

### 3.1.2 Criterios por sección en UEFI

1. **Boot — Modo de arranque y almacenamiento:** selecciona **UEFI** y deshabilita **Legacy/CSM**. No cambies el modo NVMe/VMD/RST/RAID salvo que hayas identificado un problema concreto.
2. **Security > Secure Boot:** Ventoy puede arrancar con Secure Boot mediante su clave, pero su política predeterminada omite la comprobación Secure Boot de los ejecutables EFI posteriores. Si necesitas que se aplique la política del firmware a cada ejecutable, configura `VTOY_SECURE_BOOT_POLICY` en `1` en `/ventoy/ventoy.json`, dentro de la partición de datos. Si el archivo ya existe, conserva sus demás opciones y agrega esta clave dentro de `control`; no reemplaces la configuración existente. Ejemplo mínimo:

   ```json
   {
     "control": [{ "VTOY_SECURE_BOOT_POLICY": "1" }]
   }
   ```

   Si no puedes verificar/configurar esa política o Manjaro no arranca con ella, deshabilita Secure Boot temporalmente para instalar y registra el cambio.

3. **Boot — Fast Boot:** deshabilítalo únicamente si el puerto USB no aparece o no puedes entrar al menú de arranque con `Esc`.
4. **Security > Administrator Password:** es opcional. Actívala solo si puedes custodiarla y asumes que perderla puede requerir servicio técnico.
5. **Advanced > AMD V / SVM Mode (o equivalente):** mantén la virtualización habilitada si usarás contenedores o máquinas virtuales; no la cambies por inercia.
6. **TPM:** mantenlo habilitado; no es necesario deshabilitarlo para instalar Manjaro.
7. **Actualización de BIOS:** hazla solo desde la página de ASUS correspondiente al SKU exacto y con energía estable.

### 3.1.3 Explicación rápida

- **UEFI** permite cargar Ventoy y el gestor de arranque moderno de Manjaro desde una tabla GPT.
- **Secure Boot** verifica componentes EFI firmados. Deshabilitarlo reduce esa barrera; Ventoy, por defecto, ofrece una política que la omite después de cargar su propio entorno.
- **Fast Boot** puede omitir parte de la detección inicial del USB.
- La **contraseña UEFI** protege cambios de arranque, pero no cifra el SSD.
- Cambiar **NVMe, RAID, RST o VMD** puede impedir que Windows o el Live USB detecten el disco.

### 3.1.4 Prueba de Ventoy con Secure Boot

1. Enciende el ASUS y presiona `Esc` para abrir el **Boot Menu**.
2. Selecciona la entrada **UEFI** correspondiente a la memoria USB de Ventoy (no una entrada Legacy).
3. Si mantienes Secure Boot habilitado, completa el enrolamiento de la clave de Ventoy únicamente después de verificar la descarga y confirmar que la pantalla corresponde al proceso oficial documentado por Ventoy.
4. Elige la ISO de Manjaro dentro del menú de Ventoy.
5. Si Manjaro no inicia con Secure Boot habilitado, no asumas que el enrolamiento de la clave de Ventoy resolvió la validación de la cadena de arranque de la distribución. Aplica el procedimiento temporal descrito en el apartado siguiente.

_Verificación:_ Ventoy abre su menú y el entorno live de Manjaro llega al escritorio o consola. No confundas “Ventoy pudo iniciar” con “todos los ejecutables EFI posteriores fueron validados por Secure Boot”. Consulta la política de Secure Boot de Ventoy antes de decidir si mantienes esta protección.

### 3.1.5 Si Secure Boot impide arrancar Ventoy o Manjaro

Sigue este orden:

1. Confirma que elegiste la entrada UEFI del USB y no una entrada Legacy.
2. Verifica que Ventoy se descargó del repositorio oficial y que su SHA-256 coincide.
3. Si quieres mantener Secure Boot, sigue la guía oficial de Ventoy y configura su política para respetar la política UEFI (`VTOY_SECURE_BOOT_POLICY=1`). Ten presente que algunas funciones de Ventoy dejan de estar disponibles con esa política.
4. Repite la prueba.
5. Si el firmware o la ISO no son compatibles con esa cadena, deshabilita Secure Boot solo durante la instalación y anota el cambio.

_Verificación:_ El equipo arranca el USB o el cambio temporal queda registrado. No deshabilites TPM, contraseña de BIOS, AMD-V/SVM ni NVMe para intentar resolver un fallo de Secure Boot.

# Fase 4 — Instalación con Calamares

## 4.1 Configuración regional

En Calamares usa:

| Campo              | Valor                                                                           |
| :----------------- | :------------------------------------------------------------------------------ |
| Idioma del sistema | American English (United States)                                                |
| Código locale      | `en_US.UTF-8`                                                                   |
| Zona horaria       | `America/Bogota`                                                                |
| Números y fechas   | Español (Colombia), si el instalador permite seleccionar la región por separado |
| Modelo de teclado  | Generic 105-key PC                                                              |
| Teclado integrado  | Spanish (Latin American) / Default                                              |
| Segundo teclado    | English (US), después de instalar                                               |

## 4.2 Usuario

Crea una cuenta normal para el uso diario.

No uses la cuenta diaria como `root`. Usa `sudo` solo en comandos administrativos.

Configura una contraseña larga y única para la cuenta diaria. El procedimiento base no cifra el disco, por lo que esta contraseña protege la sesión, pero no cifra los datos almacenados en el SSD.

## 4.3 Particionado automático

En **Partitions** selecciona el disco Samsung `/dev/nvme0n1` y comprueba cuidadosamente que sea el disco interno correcto. La operación de borrado es destructiva.

Selecciona, si está disponible en esa versión de Calamares:

```text
Erase disk + Swap (with Hibernate) + Btrfs
```

Antes de confirmar, revisa en la vista previa:

1. Que el disco seleccionado sea `/dev/nvme0n1`, no el USB.
2. Que el esquema sea GPT y el arranque sea UEFI.
3. Que exista una partición EFI FAT32.
4. Que la raíz use Btrfs.
5. Que exista swap y que su tamaño se corresponda con la opción elegida.

No des por hecho un tamaño fijo para EFI o swap: puede variar según la configuración de Calamares y la versión de Manjaro. La opción “with Hibernate” tampoco garantiza por sí sola que el sistema pueda reanudar desde una imagen de hibernación; eso se valida en la Fase 12.

Cuando termine:

1. Reinicia.
2. Retira el USB si Calamares lo indica.
3. Inicia sesión con el usuario normal.

# Fase 5 — Primer arranque y actualización

## 5.1 Actualizar los espejos

```sh
sudo pacman-mirrors --fasttrack 5
```

Selecciona hasta cinco espejos disponibles según velocidad y estado de sincronización.

## 5.2 Actualización completa

Primero lee los avisos de Manjaro, especialmente cuando haya cambios grandes:

```text
https://manjaro.org/news/
```

Luego ejecuta:

```sh
sudo pacman -Syu
```

Este comando sincroniza las bases de datos y realiza una actualización completa del sistema.

No ejecutes actualizaciones parciales:

```sh
sudo pacman -Sy paquete
```

Tampoco mezcles repositorios de Arch con Manjaro ni fuerces versiones de paquetes de distribuciones distintas.

## 5.3 Reinicio y comprobación

Reinicia si se actualizó el kernel, el controlador gráfico o componentes centrales del sistema:

```sh
sudo reboot
```

Comprueba la distribución:

```sh
cat /etc/os-release
```

Debe mostrar `Manjaro Linux` y el nombre de la versión instalada.

Comprueba el kernel activo:

```sh
uname -r
```

Revisa unidades fallidas:

```sh
systemctl --failed
```

Si aparece alguna unidad, consulta su estado antes de continuar; una unidad fallida no siempre significa que el sistema completo esté roto:

```sh
systemctl status nombre-de-la-unidad.service
```

## 5.4 Revisar Secure Boot y Fast Boot después de instalar

No restaures Secure Boot automáticamente ni selecciones “Restore Factory Keys” como solución genérica. La instalación normal de Manjaro no garantiza que todos los componentes de la cadena de arranque —gestor, kernel y módulos propietarios como NVIDIA— estén firmados y sean aceptados por las claves del firmware.

| Ajuste                 | Qué hacer después de instalar                                                         | Criterio para cambiarlo                                                                                             |
| :--------------------- | :------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------ |
| Secure Boot            | Mantenerlo deshabilitado si fue necesario desactivarlo para instalar.                 | Habilitarlo solo después de preparar y probar una cadena completa de arranque firmada y compatible con el firmware. |
| Fast Boot del firmware | Puede mantenerse deshabilitado durante las primeras pruebas.                          | Reactivarlo solo si Ventoy, el NVMe y el menú `Esc` siguen siendo accesibles.                                       |
| Legacy/CSM             | Mantenerlo deshabilitado.                                                             | No se necesita para esta instalación UEFI.                                                                          |
| TPM                    | Mantenerlo habilitado.                                                                | No requiere cambios para esta instalación.                                                                          |
| AMD-V/SVM              | Mantenerlo habilitado si usarás virtualización.                                       | No requiere cambios para el uso normal.                                                                             |
| NVMe/VMD/RST/RAID      | Mantener el modo original.                                                            | No lo cambies después de instalar sin un motivo diagnosticado.                                                      |
| Administrator Password | Mantenerla deshabilitada, salvo que necesites proteger la configuración del firmware. | Actívala solo si puedes conservarla de forma segura.                                                                |
| BIOS/UEFI Update       | No es un ajuste temporal.                                                             | Aplica una actualización solo si corresponde al SKU exacto.                                                         |

Para considerar Secure Boot nuevamente, primero verifica el procedimiento específico de firma y enrolamiento compatible con la versión de Manjaro, el gestor de arranque utilizado y el controlador NVIDIA instalado. Si no puedes verificar todos esos elementos, es más seguro dejarlo en el estado documentado que activar una opción que impida arrancar.

# Fase 6 — Comprobación de hardware y post-instalación

## 6.1 GPU dedicada (NVIDIA RTX 3050)

- **Detección física y driver:** deben aparecer tanto AMD Radeon como NVIDIA RTX 3050 con su controlador asociado:

```sh
lspci -nnk | grep -A3 -E 'VGA|3D|Display'
```

Muestra los controladores del kernel asociados a las GPU en el bus PCI.

```sh
inxi -Gazy
```

Entrega un resumen gráfico del sistema, servidor de pantalla y controladores activos.

- **Perfil Manjaro:** confirma el perfil instalado; evita mezclar controladores libres y propietarios o instalar archivos `.run` manualmente:

```sh
mhwd -li
```

Lista los perfiles de hardware instalados por Manjaro.

- **Comunicación GPU:** debe responder sin error:

```sh
nvidia-smi
```

Verifica la comunicación con el controlador propietario de NVIDIA y muestra información de la GPU y su VRAM. Si no funciona, revisa **Manjaro Settings Manager > Hardware Configuration**, selecciona el perfil recomendado para el equipo y reinicia. No instales un controlador `.run` descargado directamente de NVIDIA sobre el controlador administrado por Manjaro.

- **Vulkan (opcional):** instala las utilidades solo si aún no están presentes:

```sh
sudo pacman -S --needed vulkan-tools
```

Comprueba los dispositivos expuestos por Vulkan:

```sh
vulkaninfo --summary
```

## 6.2 Pantalla

- En **Configuración del sistema > Pantalla y monitor**: selecciona `1920 × 1080` y `144 Hz`, si el panel expone ese modo; configura una escala cómoda.
- Activa **Adaptive-Sync** solo si el panel, el controlador y la sesión gráfica lo ofrecen y no genera parpadeo.
- **Pruebas:** HDMI, USB-C con DisplayPort, monitor externo y suspender/reanudar.

## 6.3 Wi-Fi y Bluetooth

- **Hardware y bloqueo:** comprueba que no existan bloqueos por software o hardware no deseados:

```sh
inxi -Naz
```

Resume el hardware de red y el controlador cargado.

```sh
lspci -nnk | grep -A3 -i -E 'network|wireless'
```

Muestra el adaptador inalámbrico PCI y su módulo del kernel.

```sh
lsusb
```

Lista los dispositivos USB conectados; puede ayudar a identificar adaptadores o módulos Bluetooth.

```sh
rfkill list
```

Indica si el radio Wi-Fi o Bluetooth está bloqueado por hardware o software.

- **Estado de red:** comprueba las interfaces gestionadas por NetworkManager:

```sh
nmcli device status
```

La interfaz inalámbrica debe aparecer disponible y conectarse a la red sin instalar firmware manual que no corresponda al dispositivo identificado.

## 6.4 Audio

- **Servicios:** Manjaro KDE puede traer PipeWire preinstalado. Comprueba primero:

```sh
pacman -Q pipewire pipewire-pulse wireplumber
```

Si falta alguno, instala los componentes necesarios:

```sh
sudo pacman -S --needed pipewire pipewire-pulse wireplumber
```

Si el gestor de paquetes informa un conflicto con `pulseaudio` u otro servidor de sonido, revisa la transacción propuesta y no fuerces la eliminación de paquetes a ciegas.

Comprueba los dispositivos y nodos de audio:

```sh
wpctl status
```

Muestra nodos, salidas, fuentes y volumen actual de PipeWire.

```sh
pactl info
```

Confirma que el servidor responde mediante la capa compatible con PulseAudio.

```sh
systemctl --user --failed
```

Lista los servicios de usuario que fallaron al iniciar.

- **Pruebas:** altavoces, auriculares, micrófono y salida por HDMI.

### Tabla rápida de aceptación (Fase 6)

| Bloque       | Comando / ruta clave                  | Criterio de OK                                                           |
| :----------- | :------------------------------------ | :----------------------------------------------------------------------- |
| GPU dedicada | `lspci` / `mhwd -li` / `nvidia-smi`   | RTX 3050 detectada, perfil aplicado y `nvidia-smi` operativo             |
| Pantalla     | Pantalla y monitor (KDE)              | 1920 × 1080; 144 Hz si el panel lo expone; salidas y suspensión estables |
| Red / BT     | `rfkill list` / `nmcli device status` | Dispositivos listados, sin bloqueos y conectividad funcional             |
| Audio        | `wpctl status` / `pactl info`         | PipeWire responde y las pruebas de audio funcionan                       |

# Fase 7 — Btrfs, Timeshift y snapshots

## 7.1 Confirmar el montaje

```sh
findmnt -no SOURCE,FSTYPE,OPTIONS /
```

Debe mostrar Btrfs como sistema de archivos.

Lista los subvolúmenes:

```sh
sudo btrfs subvolume list /
```

Comprueba el espacio:

```sh
sudo btrfs filesystem usage /
```

No asumas que existen subvolúmenes llamados `@`, `@home` o `@snapshots` hasta verlos en la salida.

## 7.2 Instalar y configurar Timeshift

Comprueba si ya está instalado:

```sh
pacman -Qi timeshift
```

Si el resultado indica que no se encontró el paquete, instálalo:

```sh
sudo pacman -S --needed timeshift
```

Para usar el modo **Btrfs**, Timeshift necesita un diseño compatible: el subvolumen raíz debe llamarse `@` y, si `/home` está separado, debe llamarse `@home`. Comprueba los nombres reales en la salida de `btrfs subvolume list /` y revisa las opciones de montaje de `/` con `findmnt`.

Si el diseño de Calamares no coincide con ese esquema, no fuerces la configuración Btrfs de Timeshift ni renombres subvolúmenes en un sistema ya instalado sin un plan de migración y recuperación. Puedes valorar el modo **Rsync** de Timeshift o dejar los snapshots fuera del procedimiento base.

Abre Timeshift desde el menú:

```text
Timeshift
```

Selecciona:

- Tipo: Btrfs solo si Timeshift detecta una estructura compatible; de lo contrario, valora Rsync.
- Subvolúmenes incluidos.
- Espacio reservado.
- Retención razonable.

No configures Snapper y Timeshift a la vez sin una necesidad clara. No crees integraciones personalizadas con GRUB o systemd-boot antes de verificar que la versión exacta de Manjaro las soporta.

Si habilitas snapshots programados, comprueba que el planificador requerido esté activo. En instalaciones que usan `cronie`:

```sh
systemctl status cronie.service
```

Si no está activo y Timeshift depende de ese planificador en tu instalación:

```sh
sudo systemctl enable --now cronie.service
```

## 7.3 Crear el primer snapshot

Cuando Timeshift confirme que está configurado correctamente:

```sh
sudo timeshift --create --comments 'Sistema base limpio' --tags O
```

Lista los snapshots:

```sh
sudo timeshift --list
```

Un snapshot sirve para recuperación rápida del sistema. Sigue estando en el mismo SSD y no protege los datos si el disco falla.

# Fase 8 — Firewall y servicios locales

## 8.1 Auditar puertos

```sh
sudo ss -tulpen
```

```sh
systemctl list-unit-files --state=enabled
```

Busca servicios que quizá no uses:

```sh
systemctl list-unit-files --state=enabled | grep -E 'avahi|cups|smb|nmb|sshd|bluetooth'
```

No deshabilites un servicio solo porque aparece en la salida. Identifica primero qué aplicación o función depende de él.

## 8.2 Instalar y activar UFW

```sh
sudo pacman -S --needed ufw
```

Bloquea las conexiones entrantes por defecto:

```sh
sudo ufw default deny incoming
```

Permite las conexiones salientes por defecto:

```sh
sudo ufw default allow outgoing
```

Activa las reglas:

```sh
sudo ufw enable
```

Habilita el servicio para los siguientes arranques:

```sh
sudo systemctl enable --now ufw.service
```

Comprueba el estado:

```sh
sudo ufw status verbose
```

No uses UFW y reglas manuales de nftables como administradores principales al mismo tiempo. Ten presente que algunas aplicaciones de contenedores pueden modificar reglas de red por su cuenta; esta guía usa Docker rootless.

## 8.3 Reducir servicios innecesarios

Antes de deshabilitar cualquier servicio, verifica si existe y si está activo:

```sh
systemctl list-unit-files | grep -E 'avahi-daemon|smb.service|nmb.service|cups.service|bluetooth.service'
```

Comprueba puertos, procesos y dependencias:

```sh
sudo ss -tulpen
```

Conserva CUPS si imprimes, Bluetooth si usas dispositivos Bluetooth, Avahi si compartes descubrimiento local y Samba solo si compartes archivos por SMB.

Si no utilizas descubrimiento de impresoras o equipos en red local y las unidades existen:

```sh
sudo systemctl disable --now avahi-daemon.service avahi-daemon.socket
```

Si no compartes carpetas por Samba y las unidades existen:

```sh
sudo systemctl disable --now smb.service nmb.service
```

Ejecuta cada comando solo después de confirmar que las unidades existen y que no las necesitas. Si una unidad no está instalada, omítela.

## 8.4 Permisos personales

Restringe el acceso a tu carpeta personal:

```sh
chmod 700 "$HOME"
```

Esto deja acceso completo al propietario y ninguno a grupo y otros usuarios locales. Comprueba antes que no dependas de permisos compartidos para otros usuarios locales.

# Fase 9 — Docker rootless

Docker rootless reduce el impacto de un error o vulnerabilidad frente al daemon tradicional. No convierte los contenedores en una caja completamente segura.

## 9.1 Instalar Docker y los componentes rootless

Instala Docker y Compose desde los repositorios configurados de Manjaro:

```sh
sudo pacman -S --needed docker docker-compose
```

No habilites el servicio de sistema `docker.service` para esta configuración y no añadas tu usuario al grupo `docker`.

El paquete `docker-rootless-extras` se distribuye como paquete comunitario/AUR en Arch. Comprueba su disponibilidad:

```sh
pamac search docker-rootless-extras
```

Si está disponible en AUR, revisa el origen y el `PKGBUILD` antes de instalarlo. Construye el paquete como usuario normal:

```sh
pamac build docker-rootless-extras
```

No ejecutes `pamac build` como `root` ni aceptes cambios de compilación que no hayas revisado.

## 9.2 Verificar rangos UID/GID subordinados

Comprueba si tu usuario ya tiene rangos subordinados:

```sh
grep -E "^${USER}:" /etc/subuid /etc/subgid
```

Docker rootless requiere rangos de al menos 65 536 UID y GID subordinados, además de `newuidmap` y `newgidmap`. Comprueba que las herramientas estén disponibles:

```sh
command -v newuidmap
command -v newgidmap
```

Si faltan los rangos, no copies un rango arbitrario: primero comprueba que no se solape con rangos asignados a otros usuarios. Después configura un rango libre para tu usuario en `/etc/subuid` y `/etc/subgid` con una herramienta adecuada, como `usermod`, o mediante edición administrativa cuidadosa.

La guía no asigna rangos automáticamente porque pueden existir rangos ya reservados por el sistema.

## 9.3 Evitar el daemon rootful

Comprueba las unidades del servicio de sistema:

```sh
systemctl status docker.service docker.socket
```

Si están activas, desactívalas para evitar que el cliente termine usando el daemon rootful:

```sh
sudo systemctl disable --now docker.service docker.socket
```

## 9.4 Activar Docker como servicio del usuario

Las unidades de usuario instaladas por `docker-rootless-extras` permiten ejecutar Docker sin privilegios de `root`. Recarga las unidades:

```sh
systemctl --user daemon-reload
```

Habilita Docker para el usuario:

```sh
systemctl --user enable --now docker.service
```

Comprueba su estado:

```sh
systemctl --user status docker.service
```

## 9.5 Contexto rootless

Lista los contextos:

```sh
docker context ls
```

Si no existe el contexto `rootless`, créalo:

```sh
docker context create rootless --description 'Docker sin privilegios de root' --docker "host=unix:///run/user/$(id -u)/docker.sock"
```

Selecciónalo:

```sh
docker context use rootless
```

## 9.6 Verificar

```sh
docker info
```

En `Security Options` debe aparecer `rootless`. Comprueba además que el contexto activo sea `rootless`:

```sh
docker context show
```

Prueba una imagen oficial:

```sh
docker run --rm hello-world
```

Muestra la versión de Compose:

```sh
docker compose version
```

Si necesitas que el servicio de usuario arranque también antes de iniciar sesión, habilita `linger` solo para tu cuenta:

```sh
sudo loginctl enable-linger "$USER"
```

## 9.7 Publicar puertos de desarrollo

Cuando sea suficiente el acceso local:

```sh
docker run --rm -p 127.0.0.1:8080:80 nginx
```

Explicación:

- `docker run` crea y ejecuta un contenedor.
- `--rm` elimina el contenedor al detenerlo.
- `-p 127.0.0.1:8080:80` publica el puerto 80 del contenedor como puerto 8080 en el bucle local.
- Solo el equipo local puede acceder a `http://127.0.0.1:8080`.
- Sin `127.0.0.1`, Docker puede publicar el puerto en otras interfaces, según el modo de red utilizado.

No publiques puertos en `0.0.0.0` sin necesidad.

No montes estas rutas dentro de contenedores no confiables:

- `/`.
- `~/.ssh`.
- `/etc`.
- El socket de Docker.
- Archivos de contraseñas o tokens.

# Fase 10 — Git, GitHub y SSH

## 10.1 Herramientas base

```sh
sudo pacman -S --needed git base-devel fastfetch
```

## 10.2 Configuración de Git

```sh
git config --global init.defaultBranch main
```

Define `main` como el nombre de la rama inicial al crear nuevos repositorios.

```sh
git config --global user.name 'nombre'
```

Establece tu nombre visible en los commits.

```sh
git config --global user.email 'correo@ejemplo.com'
```

Asocia el correo electrónico que quedará registrado en tus commits.

### Verificación

```sh
git config --list --show-origin | grep -E 'user\.|init\.defaultBranch'
```

Confirma los valores activos y muestra la ruta exacta del archivo donde está definida cada clave.

## 10.3 Clave SSH

Crea el directorio:

```sh
mkdir -p ~/.ssh
```

Restringe permisos:

```sh
chmod 700 ~/.ssh
```

Usa este formato:

```text
id_<algoritmo>_<servicio-o-entorno>_<usuario-o-dispositivo>
```

Para tu cuenta GitHub usa:

```text
id_ed25519_github_fullsdm
```

Crea la llave:

```sh
ssh-keygen -t ed25519 -a 64 -C 'github-fullsdm' -f ~/.ssh/id_ed25519_github_fullsdm
```

Protege la clave privada y ajusta permisos de la pública:

```sh
chmod 600 ~/.ssh/id_ed25519_github_fullsdm
chmod 644 ~/.ssh/id_ed25519_github_fullsdm.pub
```

Muestra la clave pública:

```sh
cat ~/.ssh/id_ed25519_github_fullsdm.pub
```

Registra la llave `.pub` en tu cuenta de GitHub. No compartas ni copies archivos sin la extensión `.pub`.

### Verificación de permisos SSH

Comprueba que `id_ed25519_github_fullsdm` tenga permisos `600` (`-rw-------`) y `id_ed25519_github_fullsdm.pub` tenga `644` (`-rw-r--r--`), sin escritura para grupo ni terceros:

```sh
ls -la ~/.ssh
```

## 10.4 Configuración SSH

Crea el archivo:

```sh
nano ~/.ssh/config
```

Ejemplo:

```sshconfig
Host github-fullsdm
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github_fullsdm
    IdentitiesOnly yes
```

Protege el archivo:

```sh
chmod 600 ~/.ssh/config
```

Para clonar con esa identidad:

```sh
git clone git@github-fullsdm:fullsdm/repositorio.git
```

### Verificación de conexión SSH

Comprueba que GitHub autentica con el alias configurado. GitHub suele mostrar un mensaje de bienvenida; el comando puede terminar con código de salida distinto de cero porque no ofrece acceso shell:

```sh
ssh -T git@github-fullsdm
```

## 10.5 Firmar commits

Después de registrar la clave pública como clave de firma en GitHub:

```sh
git config --global gpg.format ssh
git config --global commit.gpgsign true
git config --global user.signingkey ~/.ssh/id_ed25519_github_fullsdm.pub
```

Configura la identidad de firma dentro de cada repositorio si trabajas con más de una cuenta.

### Verificación de firma SSH

Comprueba que Git tenga activada la firma SSH y la clave correcta:

```sh
git config --list --show-origin | grep -E 'gpg\.format|commit\.gpgsign|user\.signingkey'
```

# Fase 11 — Tailscale y SSH remoto

Tailscale y SSH son opcionales. Instálalos solo si necesitas administrar el portátil desde otro dispositivo.

## 11.1 Instalar y conectar Tailscale

```sh
sudo pacman -S --needed tailscale openssh
```

Habilita Tailscale:

```sh
sudo systemctl enable --now tailscaled
```

Conéctate:

```sh
sudo tailscale up
```

Completa el inicio de sesión en la página que indique el comando y comprueba el estado:

```sh
tailscale status
```

## 11.2 Crear llaves autorizadas

Crea el directorio SSH y restringe sus permisos:

```sh
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Crea el archivo de llaves autorizadas:

```sh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Pega en ese archivo únicamente la clave pública del dispositivo remoto, en una sola línea por clave. Verifica que el archivo contiene una clave válida antes de deshabilitar la autenticación por contraseña:

```sh
ssh-keygen -lf ~/.ssh/authorized_keys
```

## 11.3 Endurecer SSH

Crea el archivo:

```sh
sudo nano /etc/ssh/sshd_config.d/90-local-hardening.conf
```

Contenido recomendado:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
X11Forwarding no
MaxAuthTries 3
```

Antes de reiniciar o habilitar el servicio, comprueba la sintaxis:

```sh
sudo sshd -t
```

No continúes si el comando informa errores. Mantén abierta la sesión local y prueba la autenticación desde otro dispositivo antes de cerrar cualquier sesión administrativa.

Habilita SSH:

```sh
sudo systemctl enable --now sshd
```

Permite SSH solo por la interfaz de Tailscale:

```sh
sudo ufw allow in on tailscale0 to any port 22 proto tcp
```

Comprueba las reglas y el socket de escucha:

```sh
sudo ufw status verbose
sudo ss -ltnp | grep ':22'
```

No abras `22/tcp` en todas las interfaces. UFW debe mantener bloqueadas las conexiones entrantes por defecto y permitir SSH únicamente por `tailscale0`.

# Fase 12 — Hibernación

La opción de particionado “Swap (with Hibernate)” prepara espacio de swap, pero no garantiza que la hibernación funcione. El tamaño real, el tipo de swap y la configuración de reanudación deben comprobarse en el sistema instalado.

## 12.1 Diagnóstico

```sh
free -h
```

```sh
swapon --show=NAME,TYPE,SIZE,USED,PRIO
```

```sh
lsblk -f
```

```sh
cat /sys/power/state
```

```sh
cat /sys/power/mem_sleep
```

```sh
cat /proc/cmdline
```

Comprueba si aparece `disk` como estado disponible y si la línea del kernel incluye los parámetros `resume` necesarios para el tipo de swap utilizado. No copies UUID de ejemplos: deben corresponder a tu instalación.

## 12.2 Probar suspensión normal

Desde KDE suspende el equipo y vuelve a encenderlo.

Comprueba:

- Pantalla.
- GPU.
- Wi-Fi.
- Bluetooth.
- Audio.
- USB-C y HDMI.

No pruebes hibernación hasta que la suspensión normal sea estable.

## 12.3 Probar hibernación solo si está preparada

Cuando hayas confirmado el soporte de la versión exacta de Manjaro, el tipo y tamaño de swap y la configuración de reanudación:

```sh
sudo systemctl hibernate
```

Guarda tus datos antes de la prueba y conecta el cargador. Comprueba que el sistema restaura la sesión y los datos abiertos después de encenderlo.

Si no recupera correctamente:

```sh
journalctl -b -1 -p err --no-pager
```

No edites `mkinitcpio.conf`, GRUB ni los parámetros del kernel automáticamente con `sed`. Las opciones `resume` dependen del UUID y del tipo de swap.

# Fase 13 — Herramientas de desarrollo, paquetes y opcionales

Instala solo lo que uses. Los paquetes de AUR son contenido comunitario no auditado por los repositorios oficiales. Revisa siempre el `PKGBUILD` y los archivos auxiliares antes de compilar, y nunca ejecutes `makepkg`, `yay` ni `pamac build` como `root`.

## 13.1 Gestión de paquetes, limpieza y auditoría AUR

### Desinstalación de Firefox e instalación de `yay`

Si realmente no necesitas Firefox, elimina el paquete:

```sh
sudo pacman -Rs firefox
```

Elimina Firefox y las dependencias que se instalaron únicamente para él y que no son requeridas por otros programas. Lee la lista que ofrece `pacman` antes de confirmar.

Asegura las herramientas de compilación:

```sh
sudo pacman -S --needed base-devel git
```

`yay` es un ayudante de AUR, no debe tratarse como un paquete oficial garantizado de Manjaro. Descarga su receta desde el AUR:

```sh
git clone https://aur.archlinux.org/yay.git
cd yay
```

Revisa los archivos antes de compilar:

```sh
less PKGBUILD
ls -la
```

Si el `PKGBUILD`, las fuentes y los archivos auxiliares son aceptables, compila e instala como usuario normal:

```sh
makepkg -si
```

Vuelve a tu directorio personal y comprueba la versión:

```sh
cd "$HOME"
yay --version
```

### Cuándo usar `pacman`, `pamac` y `yay`

| Herramienta | Uso principal                                          |                `sudo`                | Precaución                              |
| :---------- | :----------------------------------------------------- | :----------------------------------: | :-------------------------------------- |
| `pacman`    | Actualización completa (`-Syu`) y paquetes oficiales   | Sí, para operaciones administrativas | Evita actualizaciones parciales (`-Sy`) |
| `pamac`     | Búsquedas y gestión gráfica o AUR, según configuración |                  No                  | Nunca ejecutar con `sudo`               |
| `yay`       | Consulta e instalación de paquetes AUR                 |                  No                  | Auditar `PKGBUILD` antes de compilar    |

### Auditoría de seguridad de un `PKGBUILD` antes de instalar desde AUR

Descarga los archivos del paquete sin compilar ni instalar:

```sh
yay -G nombre-del-paquete
cd nombre-del-paquete
```

Muestra el `PKGBUILD` y los archivos auxiliares:

```sh
cat PKGBUILD
ls -la
```

Reglas antes de compilar con `makepkg -si` (nunca como `root`):

1. Revisa el `PKGBUILD` y el archivo `.install`, si existe.
2. Verifica que `url=` y `source=(...)` apunten al dominio oficial o a un repositorio legítimo.
3. Confirma hashes reales en `sha256sums=(...)` o `b2sums=(...)`; no aceptes `SKIP` sin justificación.
4. Revisa `prepare()`, `build()` y `package()` en busca de descargas ejecutables (`curl ... | sh`), cargas ofuscadas (`base64 -d`) o escrituras fuera de `$pkgdir`.
5. Lee la diferencia entre versiones y comentarios recientes del paquete si hay cambios inesperados.

### Verificación de herramientas y limpieza

```sh
pacman -Qi firefox 2>/dev/null || echo 'Firefox no instalado'
```

Confirma que Firefox ya no está registrado en la base de datos de `pacman`.

```sh
yay --version
```

Verifica que `yay` responde.

## 13.2 Programas principales (orden recomendado)

Nota sobre ofimática: no se instalará LibreOffice ni OnlyOffice; se usarán Google Workspace Web y Microsoft 365 Web.

### Utilidades y acceso remoto

`fastfetch` se instaló en la Fase 10. Ejecútalo para consultar el equipo:

```sh
fastfetch
```

Opcional — mostrar `fastfetch` automáticamente al abrir una terminal interactiva Bash:

```sh
grep -qxF 'fastfetch' ~/.bashrc || echo 'fastfetch' >> ~/.bashrc
```

Añade la línea al final de `~/.bashrc` solo si aún no existe. Si usas Zsh, aplica el ajuste en `~/.zshrc`.

Instala Google Chrome desde AUR después de revisar su receta:

```sh
yay -S google-chrome
```

Instala el binario de AnyDesk desde AUR para soporte remoto, si lo necesitas:

```sh
yay -S anydesk-bin
```

Si el paquete instaló `anydesk.service` y no deseas que el servicio entrante quede activo al iniciar, comprueba primero que la unidad existe:

```sh
systemctl list-unit-files anydesk.service
```

Solo si aparece:

```sh
sudo systemctl disable --now anydesk.service
```

Comprueba el estado si la unidad está instalada:

```sh
systemctl is-enabled anydesk.service
```

### Desarrollo, bases de datos y APIs

Busca DBeaver en los repositorios oficiales:

```sh
pacman -Ss dbeaver
```

Si el paquete exacto aparece en los repositorios configurados:

```sh
sudo pacman -S --needed dbeaver
```

Verifica la disponibilidad de Visual Studio Code:

```sh
pamac search visual-studio-code
```

Instala la distribución de binarios de Microsoft desde AUR, previa auditoría de `PKGBUILD`:

```sh
yay -S visual-studio-code-bin
```

Verifica la disponibilidad de Bruno:

```sh
pamac search bruno
```

Instala Bruno desde AUR, previa auditoría de `PKGBUILD`:

```sh
yay -S bruno-bin
```

Bruno es un cliente de APIs local y de código abierto; comprueba las condiciones y dependencias de la versión publicada antes de instalar.

### Diseño

```sh
sudo pacman -S --needed gimp
```

Instala GIMP para edición de imágenes.

## 13.3 Juegos

Instala Steam desde los repositorios configurados de Manjaro:

```sh
sudo pacman -S --needed steam
```

Comprueba que el soporte de 32 bits esté disponible y que el controlador NVIDIA de 32 bits corresponda a la misma rama que el controlador instalado. Para la GPU integrada AMD, Vulkan puede requerir los paquetes `vulkan-radeon` y `lib32-vulkan-radeon`; para NVIDIA, el paquete `lib32-nvidia-utils` debe coincidir con la versión del controlador propietario. No mezcles ramas de controladores.

Comprueba los paquetes instalados:

```sh
pacman -Q vulkan-radeon lib32-vulkan-radeon lib32-nvidia-utils
```

Si algún paquete no está instalado, confirma primero el perfil gráfico aplicado en **Manjaro Settings Manager > Hardware Configuration** y selecciona las bibliotecas de 32 bits compatibles con ese perfil.

Comprueba si existe un paquete de Minecraft en los repositorios configurados:

```sh
pacman -Si minecraft-launcher
```

Instálalo únicamente si el comando muestra un paquete disponible y su origen es el repositorio esperado:

```sh
sudo pacman -S --needed minecraft-launcher
```

Si no aparece, no ejecutes el comando de instalación; usa el canal oficial del proyecto o un paquete comunitario después de verificar su procedencia y firma.

Comprueba la GPU dedicada:

```sh
nvidia-smi
```

Verifica el soporte Vulkan:

```sh
vulkaninfo --summary
```

Las utilidades Vulkan se instalaron, si eran necesarias, en la Fase 6. Si omitiste esa instalación y ahora necesitas probar juegos, instala `vulkan-tools` antes de ejecutar `vulkaninfo`.

## 13.4 Programas pesados / opcionales futuros

Instala solo cuando los necesites. En paquetes AUR, audita siempre el `PKGBUILD` antes de confirmar.

### Entorno Java y Android

```sh
grep -E 'vmx|svm' /proc/cpuinfo
```

Comprueba los indicadores de virtualización por hardware antes de usar emuladores pesados. La presencia de esos indicadores no confirma por sí sola que KVM esté configurado y disponible.

Instala OpenJDK 21 desde los repositorios oficiales:

```sh
sudo pacman -S --needed jdk21-openjdk
```

Establece OpenJDK 21 como versión predeterminada si hay varias JVM instaladas:

```sh
sudo archlinux-java set java-21-openjdk
```

Instala IntelliJ IDEA Community Edition desde el repositorio oficial si está disponible; si no, utiliza AUR después de auditar el `PKGBUILD`:

```sh
if pacman -Si intellij-idea-community-edition >/dev/null 2>&1; then
    sudo pacman -S --needed intellij-idea-community-edition
else
    yay -S intellij-idea-community-edition
fi
```

Android Studio puede instalarse desde el repositorio configurado o AUR, según la versión de Manjaro:

```sh
if pacman -Si android-studio >/dev/null 2>&1; then
    sudo pacman -S --needed android-studio
else
    yay -S android-studio
fi
```

Si el paquete se instala desde AUR, audita su `PKGBUILD` antes de confirmar.

### Creación 3D y motores de juego

```sh
sudo pacman -S --needed blender
```

Instala Blender desde los repositorios oficiales.

Unity Hub puede instalarse desde AUR:

```sh
yay -S unityhub
```

Revisa su `PKGBUILD` antes de confirmar.

### Verificación de entorno Java y paquetes opcionales

```sh
archlinux-java status
```

Lista los entornos Java instalados y muestra cuál está activo por defecto.

```sh
java -version
```

Confirma en consola que la JVM activa corresponde a OpenJDK 21.

# Fase 14 — Recuperación

## 14.1 Diagnóstico rápido

```sh
systemctl --failed
```

```sh
journalctl -p err -b --no-pager
```

```sh
sudo ss -tulpen
```

```sh
lsblk -f
```

```sh
sudo btrfs filesystem usage /
```

```sh
sudo ufw status verbose
```

## 14.2 Recuperación desde Live USB

Arranca el USB Ventoy en modo UEFI y abre el entorno live de Manjaro.

Identifica:

- `/dev/nvme0n1`.
- La partición EFI.
- La partición Btrfs.
- Los subvolúmenes Btrfs.
- La partición LUKS, solo si realmente configuraste cifrado (el procedimiento base no lo activa).

Ejemplo para listar dispositivos:

```sh
lsblk -e7 -o NAME,PATH,SIZE,TYPE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS
```

Si el disco está cifrado con LUKS, abre **solo la partición LUKS confirmada** en la salida anterior. `/dev/nvme0n1p2` es un ejemplo, no un valor predeterminado:

```sh
sudo cryptsetup open /dev/nvme0n1p2 cryptroot
```

No ejecutes `mkfs`, `cryptsetup luksFormat` ni `dd` sobre el disco de Manjaro durante una recuperación.

Para listar subvolúmenes, primero monta el sistema Btrfs en modo de solo lectura usando la partición o el dispositivo mapeado correcto. Si el sistema está cifrado, utiliza `/dev/mapper/cryptroot`; si no, sustituye por la partición Btrfs identificada:

```sh
sudo mkdir -p /mnt/recovery
sudo mount -o ro,subvolid=5 /dev/mapper/cryptroot /mnt/recovery
sudo btrfs subvolume list /mnt/recovery
```

Si no hay cifrado, la segunda línea debe usar la partición Btrfs real, por ejemplo `/dev/nvme0n1pX`, nunca el disco completo salvo que la tabla de particiones confirme que corresponde. Después desmonta:

```sh
sudo umount /mnt/recovery
```

Montar el sistema, reparar el gestor de arranque o restaurar snapshots depende del diseño real instalado. No mezcles instrucciones de GRUB, systemd-boot, Debian o Fedora. La instalación estándar de Manjaro suele usar GRUB; confirma el gestor real antes de aplicar comandos de reparación.

## 14.3 Arranque con un kernel antiguo

Si una actualización rompe el arranque:

1. Reinicia.
2. Abre el menú de arranque de Manjaro/GRUB.
3. Entra en las opciones avanzadas si están disponibles.
4. Elige un kernel conocido y estable.
5. Inicia sesión.
6. Consulta los errores del arranque anterior.

```sh
journalctl -b -1 -p err --no-pager
```

No cambies de kernel ni reinstales controladores hasta identificar el error real.

# Fase 15 — Mantenimiento semanal y mensual

## 15.1 Actualización semanal

Antes de actualizar:

1. Lee los avisos de Manjaro.
2. Crea un snapshot si Timeshift está configurado y el espacio disponible es suficiente.
3. Confirma que el disco tiene espacio libre.

Actualiza:

```sh
sudo pacman -Syu
```

Reinicia si se actualizó el kernel o la GPU. Comprueba las unidades fallidas:

```sh
systemctl --failed
```

## 15.2 Revisión mensual

```sh
df -h /
```

```sh
sudo btrfs filesystem usage /
```

```sh
sudo ufw status verbose
```

```sh
sudo ss -tulpen
```

Si Timeshift está instalado y configurado:

```sh
sudo timeshift --list
```

# Lista final de aceptación

Marca cada punto solo después de comprobar el resultado real.

- [ ] El USB fue identificado inequívocamente como `/dev/sdX`.
- [ ] Ventoy 1.1.19 fue verificado por SHA-256 antes de ejecutarse.
- [ ] Ventoy solo fue instalado en `/dev/sdX`, no en el SSD.
- [ ] La ISO de Manjaro tiene checksum correcto, si el proveedor lo publica.
- [ ] La firma GPG de la ISO es correcta y la huella coincide con una clave oficial.
- [ ] El firmware arranca en UEFI y Legacy/CSM está deshabilitado.
- [ ] El estado de Secure Boot queda documentado y su política se entiende.
- [ ] El instalador detecta `/dev/nvme0n1`.
- [ ] El disco Samsung es el seleccionado y se confirmó el borrado completo.
- [ ] La partición EFI es FAT32 y tiene el tamaño que muestra el particionado aplicado.
- [ ] Manjaro usa Btrfs.
- [ ] La swap existe y su tamaño real quedó anotado.
- [ ] La hibernación solo se marca como lista después de probar la reanudación completa.
- [ ] El sistema arranca en inglés estadounidense.
- [ ] La zona horaria es `America/Bogota`.
- [ ] El teclado interno usa el mapa latinoamericano.
- [ ] El teclado externo usa English (US), si está conectado y configurado.
- [ ] `pacman -Syu` terminó sin errores.
- [ ] NVIDIA `nvidia-smi` funciona.
- [ ] Los gráficos integrados AMD siguen disponibles.
- [ ] Wi-Fi y Bluetooth funcionan.
- [ ] La pantalla llega a 1920 × 1080 y 144 Hz, si el panel expone ese modo.
- [ ] El audio, HDMI y USB-C fueron probados.
- [ ] UFW bloquea entradas no solicitadas y permite salida.
- [ ] Timeshift crea y lista snapshots si la estructura Btrfs es compatible y se configuró.
- [ ] Docker rootless funciona y `docker info` muestra `rootless`.
- [ ] El usuario no pertenece al grupo `docker`.
- [ ] Git tiene nombre y correo correctos.
- [ ] Las llaves SSH privadas están protegidas.
- [ ] Tailscale y SSH solo están activos si son necesarios.
- [ ] SSH no acepta contraseña ni acceso directo de `root`, si se habilitó SSH remoto.
- [ ] Las copias externas siguen fuera del procedimiento base.

# Criterio de sistema terminado

El sistema se considera listo para uso diario cuando:

1. Arranca sin errores que afecten al uso normal.
2. Arranca sin una contraseña adicional de cifrado, de acuerdo con el diseño base sin cifrado del SSD.
3. KDE inicia con el idioma y teclado previstos.
4. Pantalla, Wi-Fi, Bluetooth, audio y GPU funcionan.
5. El sistema está actualizado.
6. UFW bloquea entradas no solicitadas.
7. Docker funciona como usuario y no como daemon rootful.
8. Las copias externas quedan fuera del procedimiento base y solo se agregarán si las solicitas después.
9. La hibernación se desactiva o se considera soportada solo después de probarla.
10. El estado real de Secure Boot queda registrado y no se habilita sin una cadena de arranque firmada y probada.

# Registro de cambios para la revisión

Usa esta sección para anotar correcciones futuras:

| Fecha | Sección | Corrección |
| :---- | :------ | :--------- |
|       |         |            |
|       |         |            |
|       |         |            |

# Referencias oficiales

- Manjaro: https://manjaro.org/
- Manjaro Wiki: https://wiki.manjaro.org/
- Manjaro — verificar la firma GPG de las ISO: https://wiki.manjaro.org/index.php?title=How-to_verify_GPG_key_of_official_.ISO_images/en
- Manjaro — configurar tarjetas gráficas: https://wiki.manjaro.org/index.php?title=Configure_Graphics_Cards
- Manjaro — Btrfs: https://wiki.manjaro.org/index.php?title=Btrfs
- Ventoy — repositorio de lanzamientos: https://github.com/ventoy/Ventoy/releases
- Ventoy — documentación de Secure Boot: https://www.ventoy.net/en/doc_secure.html
- Ventoy — política de Secure Boot: https://github.com/ventoy/Ventoy/blob/master/SecureBoot.md
- Arch Wiki — Docker: https://wiki.archlinux.org/title/Docker
- Docker — modo rootless: https://docs.docker.com/engine/security/rootless/
- Arch Wiki — UFW: https://wiki.archlinux.org/title/ufw
- Arch Wiki — Timeshift: https://wiki.archlinux.org/title/Timeshift
- Arch Wiki — AUR: https://wiki.archlinux.org/title/Arch_User_Repository
- Arch Wiki — NVIDIA: https://wiki.archlinux.org/title/NVIDIA
- Arch Wiki — Btrfs: https://wiki.archlinux.org/title/Btrfs
- Arch Wiki — dm-crypt: https://wiki.archlinux.org/title/Dm-crypt
- Tailscale: https://tailscale.com/
- OpenSSH: https://www.openssh.com/
