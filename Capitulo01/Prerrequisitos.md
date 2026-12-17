# Prerrequisitos

Este archivo es para quien prepara el equipo **antes** del taller. La persona participante no instala programas ni ejecuta los comandos de esta página. Ella sigue solo la [guía de la práctica](README.md).

El taller se realiza en **Windows Server**, con **Visual Studio Code** ya abierto en ese equipo (por ejemplo, por Escritorio remoto). El cuaderno corre en el propio servidor: no usa base de datos, contenedor ni API. El único servicio externo es **Microsoft 365 Copilot Chat Básico**, que la persona participante abre en el navegador para contrastar respuestas.

## Equipo

| Condición | Valor |
|---|---|
| Sistema operativo | Windows Server con escritorio |
| Procesador | 64 bits, al menos 2 núcleos a 2.0 GHz |
| Memoria | Mínimo 8 GB; se recomiendan 16 GB |
| Disco libre | Al menos 5 GB |
| Pantalla | Resolución mínima de 1366x768 |
| Internet | Por cable (Ethernet) durante esta preparación; durante el taller, acceso a Microsoft 365 Copilot Chat |
| Permisos | La cuenta puede instalar programas para sí misma y crear la carpeta `C:\Taller` |
| Cuenta de Microsoft 365 | La persona participante entra con una cuenta que tiene Copilot Chat |

## Programas que deben quedar instalados

| Programa | Versión |
|---|---|
| Visual Studio Code | Actual |
| Python | 3.11.9 |
| pip | 23.3.2 |
| NumPy | 1.26.4 |
| pandas | 2.2.0 |
| matplotlib | 3.8.2 |
| scikit-learn | 1.4.0 |
| ipykernel | 6.29.0 |

Extensiones de Visual Studio Code, para la misma cuenta:

- Python (Microsoft)
- Jupyter (Microsoft)
- Spanish Language Pack (recomendado, para que los menús coincidan con la guía)

`python` debe responder en PowerShell sin activar un entorno. Al escribir `python --version` debe aparecer `Python 3.11.9`.

Los materiales de la práctica deben quedar en `C:\Taller\Capitulo01\materiales` (paso 9).

## Instalación

Haga esta preparación una sola vez, con la cuenta que usará el participante. Los comandos se escriben en **PowerShell**. Un comando es una instrucción de una línea: se escribe, se pulsa Enter y se espera a que el cursor vuelva a quedar libre antes de escribir la siguiente.

### 1. Abrir PowerShell

1. En el escritorio del servidor, abra el menú Inicio.
2. Escriba `PowerShell`.
3. Abra **Windows PowerShell**.

El título de la ventana debe decir PowerShell. Si dice Símbolo del sistema, ciérrela y abra PowerShell.

### 2. Permitir la descarga segura

Este comando le indica a Windows que use una conexión cifrada actual al descargar los instaladores. No instala nada.

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```

No muestra un resultado. Si el cursor queda libre y no aparece texto en rojo, continúe.

### 3. Instalar Python 3.11.9

Este comando descarga el instalador oficial de Python 3.11.9 y lo guarda en la carpeta temporal del usuario.

```powershell
Invoke-WebRequest -Uri "https://www.python.org/ftp/python/3.11.9/python-3.11.9-amd64.exe" -OutFile "$env:TEMP\python-3.11.9-amd64.exe" -UseBasicParsing
```

Espere a que termine. La ventana no muestra una barra de avance; el cursor vuelve cuando el archivo ya está guardado.

Este comando instala Python solo para el usuario actual, incluye pip y agrega `python` a la ruta de programas. No pide confirmar pantallas.

```powershell
Start-Process -FilePath "$env:TEMP\python-3.11.9-amd64.exe" -ArgumentList "/quiet", "InstallAllUsers=0", "PrependPath=1", "Include_pip=1", "Include_test=0" -Wait
```

La instalación puede tardar unos minutos. Cuando el cursor vuelva, Python ya está en el equipo.

Este comando actualiza, en la ventana ya abierta, la lista de programas disponibles. Así PowerShell reconoce `python` sin cerrar la ventana.

```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path", "User") + ";" + [System.Environment]::GetEnvironmentVariable("Path", "Machine")
```

Compruebe la versión. Debe imprimir `Python 3.11.9`.

```powershell
python --version
```

Si PowerShell dice que no reconoce `python`, cierre la ventana, ábrala de nuevo y repita `python --version`.

Si aparece otra versión, por ejemplo `Python 3.12.1`, el equipo ya tenía otro Python que se encuentra antes en la ruta de programas. Este comando muestra todas las copias de Python, en el orden en que Windows las busca:

```powershell
where.exe python
```

La primera línea debe terminar en `\Python311\python.exe`. Si no es así, desinstale la otra versión desde **Configuración > Aplicaciones** o quítela de la variable `Path`, cierre PowerShell, ábralo de nuevo y repita `python --version`.

### 4. Instalar pip 23.3.2 y las librerías

> **Importante: use una conexión por cable.** En este paso se descargan pip y varias librerías, en total más de 100 MB. Por wifi (inalámbrica) la descarga puede tardar mucho o cortarse. Conecte el equipo a la red con cable de red (Ethernet) antes de empezar. Si solo hay wifi, acérquese al módem y no cierre la ventana de PowerShell mientras descarga.

pip es el programa que agrega librerías a Python. Este comando deja pip en la versión 23.3.2. La opción `--disable-pip-version-check` evita que pip revise si hay versiones más nuevas, para que no aparezcan avisos de actualización; no cambia lo que se instala.

```powershell
python -m pip install --upgrade pip==23.3.2 --disable-pip-version-check
```

Al final debe verse una línea parecida a `Successfully installed pip-23.3.2`.

Este comando instala las librerías que usa el cuaderno: tablas, números, gráficos, la búsqueda BM25 y LSA, y el motor que ejecuta las celdas. Son las mismas versiones que indica el archivo `requirements.txt` de los materiales.

```powershell
python -m pip install numpy==1.26.4 pandas==2.2.0 matplotlib==3.8.2 scikit-learn==1.4.0 ipykernel==6.29.0 --disable-pip-version-check
```

Espere hasta ver `Successfully installed`. Si alguna librería ya estaba en esa versión, el mensaje puede decir que el requisito ya está cumplido. En ambos casos puede seguir.

> **Aviso sobre lo que verá en pantalla:**
>
> - La línea `Successfully installed` es larga: además de las cinco librerías, menciona otros paquetes que ellas necesitan (por ejemplo `scipy`, `ipython` o `pyzmq`), cada uno con su propio número de versión. Es normal. Lo importante es que en esa lista aparezcan `numpy-1.26.4`, `pandas-2.2.0`, `matplotlib-3.8.2`, `scikit-learn-1.4.0` e `ipykernel-6.29.0`.
> - **No actualice pip ni las librerías.** Si en algún momento ve un mensaje que sugiere una versión más reciente, ignórelo. El taller se probó con las versiones que instalan estos comandos (pip 23.3.2 y las librerías indicadas); use esas.

### 5. Registrar Python en Visual Studio Code

Este comando registra el Python instalado como kernel de Jupyter, con el nombre **Python 3.11**. Así Visual Studio Code lo reconoce para ejecutar las celdas del cuaderno.

```powershell
python -m ipykernel install --user --name rag-auditoria-py311 --display-name "Python 3.11"
```

Debe aparecer una ruta que termina en `rag-auditoria-py311` y un texto de instalación correcta.

Si PowerShell responde que no puede ejecutar scripts porque la ejecución está deshabilitada, aplique este permiso solo en la ventana actual y vuelva a lanzar el comando anterior:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Ese cambio se pierde al cerrar la ventana. No cambia la política del servidor.

### 6. Instalar Visual Studio Code

Este comando descarga el instalador de Visual Studio Code para el usuario actual.

```powershell
Invoke-WebRequest -Uri "https://update.code.visualstudio.com/latest/win32-x64-user/stable" -OutFile "$env:TEMP\VSCodeUserSetup.exe" -UseBasicParsing
```

Este comando lo instala sin abrir el editor al terminar. También agrega el comando `code`, que sirve para instalar extensiones desde PowerShell.

```powershell
Start-Process -FilePath "$env:TEMP\VSCodeUserSetup.exe" -ArgumentList "/VERYSILENT", "/NORESTART", "/MERGETASKS=!runcode" -Wait
```

Vuelva a cargar la lista de programas y compruebe que el editor responde:

```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path", "User") + ";" + [System.Environment]::GetEnvironmentVariable("Path", "Machine")
code --version
```

La primera línea debe ser un número de versión, por ejemplo `1.95.0`. Cualquier versión reciente de la edición estable sirve.

### 7. Instalar las extensiones

Cada comando agrega una extensión. Espere el texto `was successfully installed` antes de pasar al siguiente.

La extensión Python permite elegir el intérprete y ejecutar código:

```powershell
code --install-extension ms-python.python
```

La extensión Jupyter abre los cuadernos `.ipynb` y muestra el botón de ejecutar celda:

```powershell
code --install-extension ms-toolsai.jupyter
```

El paquete de idioma deja los menús en español, como en la guía del taller:

```powershell
code --install-extension MS-CEINTL.vscode-language-pack-es
```

### 8. Dejar los menús en español

1. Abra Visual Studio Code desde el menú Inicio.
2. Pulse Ctrl+Mayús+P.
3. Escriba `Configure Display Language` y pulse Enter.
4. Elija **español (es)**.
5. Pulse **Restart** cuando lo pida.

Al volver a abrir, los menús deben estar en español. Confirme que existe **Terminal > Nueva terminal**.

### 9. Copiar los materiales de la práctica

El cuaderno necesita la carpeta `materiales` completa: documentos, tablas, el componente `motor_rag.py` y el propio cuaderno. Estos comandos descargan el repositorio del curso como archivo ZIP y dejan esa carpeta en `C:\Taller\Capitulo01\materiales`.

Use el ZIP y no `git clone`. El cuaderno comprueba que cada documento sea idéntico al original (huella SHA-256). En Windows, `git clone` puede cambiar los saltos de línea de los archivos y esa comprobación falla.

Este comando descarga el ZIP en la carpeta temporal del usuario:

```powershell
Invoke-WebRequest -Uri "https://github.com/Netec-Mx/TPRACT_RAG-Priv-/archive/refs/heads/main.zip" -OutFile "$env:TEMP\TPRACT_RAG.zip" -UseBasicParsing
```

Este comando lo descomprime:

```powershell
Expand-Archive -Path "$env:TEMP\TPRACT_RAG.zip" -DestinationPath "$env:TEMP\TPRACT_RAG" -Force
```

Este comando crea `C:\Taller\Capitulo01` y copia ahí la carpeta `materiales`:

```powershell
New-Item -ItemType Directory -Force -Path "C:\Taller\Capitulo01" | Out-Null; Copy-Item -Path "$env:TEMP\TPRACT_RAG\TPRACT_RAG-Priv--main\Capitulo01\materiales" -Destination "C:\Taller\Capitulo01" -Recurse -Force
```

No muestra un resultado. Compruebe que la carpeta quedó con el cuaderno:

```powershell
Test-Path "C:\Taller\Capitulo01\materiales\01_auditoria_rag_produccion.ipynb"
```

Debe mostrar `True`.

### 10. Comprobar el acceso a Copilot Chat

1. En el servidor, abra Microsoft Edge.
2. Entre a [https://m365.cloud.microsoft/chat](https://m365.cloud.microsoft/chat) con la cuenta de Microsoft 365 que usará la persona participante.
3. Escriba `Responde solo: LISTO` y envíe el mensaje.

Debe aparecer una respuesta de Copilot. Si la página pide una licencia o no carga, avise al área de TI antes del taller: los retos 2 y 8 usan Copilot Chat.

## Checklist final

Use esta lista para confirmar que el ambiente quedó bien preparado. Siga los puntos en orden y marque cada casilla cuando haya hecho lo que indica y vea el resultado esperado. Si un resultado no coincide, vuelva al paso de la instalación señalado entre paréntesis. Las casillas se marcan con un clic en la página del taller; las marcas se guardan solo en su navegador y siguen ahí si vuelve a abrir la página.

### Python y librerías

Cierre PowerShell, ábralo de nuevo con la misma cuenta y ejecute cada comando por separado.

- [ ] Ejecute `python --version`. Debe mostrar exactamente `Python 3.11.9` (paso 3).
- [ ] Ejecute `where.exe python`. La primera línea debe terminar en `\Python311\python.exe` (paso 3).
- [ ] Ejecute `python -m pip --version`. Debe mostrar `pip 23.3.2` y una ruta que contiene `Python311` (paso 4).
- [ ] Ejecute este comando. Debe mostrar `numpy 1.26.4`, `pandas 2.2.0`, `matplotlib 3.8.2` y `scikit-learn 1.4.0` (paso 4):

  ```powershell
  python -c "import numpy, pandas, matplotlib, sklearn; print('numpy', numpy.__version__); print('pandas', pandas.__version__); print('matplotlib', matplotlib.__version__); print('scikit-learn', sklearn.__version__)"
  ```

- [ ] Ejecute `python -m pip show ipykernel`. Debe mostrar `Version: 6.29.0` (paso 4).
- [ ] Ejecute `jupyter kernelspec list`. Debe aparecer el kernel `rag-auditoria-py311` (paso 5). Si PowerShell no reconoce `jupyter`, use `python -m jupyter kernelspec list`.

### Visual Studio Code

- [ ] En PowerShell, ejecute `code --version`. Debe mostrar un número de versión (paso 6).
- [ ] En PowerShell, ejecute `code --list-extensions`. La lista debe incluir `ms-python.python`, `ms-toolsai.jupyter` y `ms-ceintl.vscode-language-pack-es` (paso 7).
- [ ] Abra Visual Studio Code. Los menús deben estar en español: en la barra superior aparece el menú **Terminal** y, al abrirlo, la opción **Nueva terminal** (paso 8).

### Cuaderno de prueba

Este cuaderno solo sirve para comprobar que Visual Studio Code ejecuta código con Python 3.11.9. Al final se borra.

- [ ] Cree el cuaderno: en Visual Studio Code seleccione **Archivo > Nuevo archivo** y elija **Jupyter Notebook**. Guárdelo con **Archivo > Guardar como**, en el **Escritorio**, con el nombre `prueba.ipynb` (paso 7).
- [ ] Elija el kernel: en la parte superior derecha del cuaderno haga clic en **Seleccionar kernel**, seleccione **Entornos de Python** y después **Python 3.11**. Debe aparecer con la versión `3.11.9` y una ruta que termina en `Python311\python.exe` (pasos 3 y 7).

  Si **Python 3.11** no aparece, cierre Visual Studio Code, vuelva a abrirlo y repita este punto. Como alternativa, después de **Seleccionar kernel** puede elegir **Kernel de Jupyter existente** (Existing Jupyter Kernel) y luego **Python 3.11**, el kernel registrado en el paso 5.

- [ ] Pulse **+ Código**, pegue `print("listo")` y ejecute la celda con el triángulo que está a su izquierda. Debajo de la celda debe aparecer `listo` (pasos 5 y 7).
- [ ] Pulse otra vez **+ Código**, pegue este código y ejecute la celda. Debajo debe aparecer un texto que empieza con `3.11.9`, por ejemplo `3.11.9 (tags/v3.11.9:...) [MSC v.1938 64 bit (AMD64)]`. Así se confirma que el cuaderno usa Python 3.11.9 y no otra versión instalada en el equipo (paso 3).

  ```python
  import sys
  print(sys.version)
  ```

### Materiales y Copilot

- [ ] Ejecute este comando en PowerShell. Debe mostrar ocho líneas `OK` y ninguna `FALLA`: los documentos son idénticos a los originales (paso 9). Si aparece `FALLA`, borre `C:\Taller\Capitulo01\materiales` y repita el paso 9 con el ZIP.

  ```powershell
  $m = Get-Content "C:\Taller\Capitulo01\materiales\manifiesto_materiales.json" -Raw | ConvertFrom-Json; $m.integridad_documentos.PSObject.Properties | ForEach-Object { if ((Get-FileHash "C:\Taller\Capitulo01\materiales\documentos\$($_.Name)" -Algorithm SHA256).Hash.ToLower() -eq $_.Value) { "OK     $($_.Name)" } else { "FALLA  $($_.Name)" } }
  ```

- [ ] En Visual Studio Code, seleccione **Archivo > Abrir carpeta** y elija `C:\Taller\Capitulo01\materiales`. En el panel izquierdo deben verse `01_auditoria_rag_produccion.ipynb`, `motor_rag.py`, `requirements.txt` y la carpeta `documentos` (paso 9). Si Visual Studio Code pregunta si confía en los autores, elija **Sí, confío en los autores**.
- [ ] En Microsoft Edge, [https://m365.cloud.microsoft/chat](https://m365.cloud.microsoft/chat) abre Copilot Chat con la cuenta de la persona participante y responde a un mensaje de prueba (paso 10).

### Equipo y seguridad

- [ ] Borre el archivo `prueba.ipynb`: cierre el cuaderno y, en el Escritorio, haga clic derecho sobre `prueba.ipynb` y elija **Eliminar**.
- [ ] Confirme que la preparación se hizo con la misma cuenta que usará el participante.
- [ ] Confirme que en el equipo no hay documentos reales de la organización ni datos personales: el taller usa solo el expediente de ejemplo.

Cuando todas las casillas estén marcadas, el ambiente está listo para la práctica.

## Qué conviene haber visto en el curso

No hace falta saber programar ni administrar el servidor. Durante el taller se ejecutan celdas ya escritas y se observa el resultado.

Conviene reconocer estas ideas del curso:

- Qué es RAG: recuperar fragmentos y usarlos como contexto de una respuesta.
- Búsqueda por palabras (BM25) y por relaciones entre textos (LSA).
- Prompts aumentados con fuentes y citas.
- Evaluación de respuestas: fundamentación, vigencia y trazabilidad.
- Observabilidad: cobertura, tamaño del contexto y latencia.
- Riesgo de instrucciones incrustadas en los documentos recuperados.

## Seguridad de la información

El taller usa solo un expediente de ejemplo. En el equipo, el cuaderno, las carpetas del ejercicio y los chats de Copilot no deben copiarse documentos reales de la organización, contraseñas, datos personales ni información operativa.
