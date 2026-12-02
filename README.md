# Aula de HPC con Slurm y BLAST+

**Duración orientativa: 1 hora.**

Desde la terminal de Codespaces entrarás por SSH al HPC simulado, enviarás trabajos con Slurm y compararás secuencias con BLAST+. Solo necesitas una cuenta de GitHub con acceso a Codespaces y el enlace:  
* [Repositorio del aula HPC del Diploma de Bioinformática](https://github.com/UPOBioinfo/aula-hpc-diploma-bioinfo-upo)

La práctica presupone manejo básico de la terminal Linux y conocimientos de FASTA/BLAST+, e introduce Slurm.

Un **trabajo** es una tarea que Slurm ejecuta a partir de un script. La **cola** muestra los trabajos que esperan y los que están en ejecución. El **nodo** es la máquina que los ejecuta. Cada Codespace por separado simula un clúster de un solo nodo y tiene su propia cola.

> [!IMPORTANT]
> Recuerda que, antes de nada, debes crear una cuenta de usuario en [GitHub](https://github.com/signup).

## 0. Entra al HPC simulado por SSH

1. Inicia sesión en GitHub y abre el [enlace](https://github.com/UPOBioinfo/aula-hpc-diploma-bioinfo-upo).
2. Pulsa **Create codespace**. Si puedes elegir máquina, usa la de **2 núcleos**.
3. Abre **Terminal → New Terminal** y ejecuta:

   ```bash
   ssh hpc@hpc-local
   ```

   `hpc` es tu usuario dentro del HPC simulado. `hpc-local` es el nombre del servidor SSH, que se ejecuta dentro de tu Codespace. La clave de la sesión y la huella del servidor se preparan al arrancar el entorno.

4. Confirma que has entrado como `hpc`, entrando a la carpeta de prácticas y comprueba que funcionan tanto Slurm como BLAST+.

   ```bash
   whoami
   cd ~/practica
   sinfo
   blastn -version
   ```

   `whoami` debe mostrar `hpc`. En `sinfo` busca la partición `docencia`, el nodo `aula01` y el estado `idle` (disponible).

   Haz los dos ejercicios siguientes dentro de esta sesión SSH. Conserva la sesión para mantener los identificadores guardados.

## 1. Envía dos trabajos y observa la cola

```bash
cat 01-cola.sbatch
```

En el script, las líneas `#SBATCH` indican a Slurm qué recursos reservar y dónde guardar la salida. Las demás líneas son los comandos del trabajo. La línea `sleep 120` hace que la tarea artificial dure al menos 2 minutos, y de ese modo nos permita ejecutar un segundo trabajo antes de que finalice el primero.

```bash
primero=$(sbatch --parsable 01-cola.sbatch)
segundo=$(sbatch --parsable 01-cola.sbatch)
printf 'Identificadores: %s y %s\n' "$primero" "$segundo"
squeue -u "$USER"
```

`sbatch` envía el script. Con `--parsable`, devuelve el identificador que guardamos en las variables `primero` o `segundo`. Finalmente, `squeue` muestra los trabajos activos y pendientes de tu usuario (si hubiera más usuarios, `squeue` sin el argumento `-u` devolvería los trabajos de todos los usuarios del clúster.

Ten en cuenta que, si ejecutaras únicamente el comando sbatch sin asignar su salida a una variable, el trabajo se enviaría igualmente, pero su identificador no quedaría almacenado en ninguna variable.

| Estado | Significado | Qué verás aquí |
|---|---|---|
| `R` | En ejecución | El primer trabajo ocupa el nodo. |
| `PD` | Pendiente | El segundo espera. Busca `(Resources)` en la última columna. |

Si ambos salen pendientes al principio, espera unos segundos y repite `squeue -u "$USER"`. La partición reserva el nodo entero para cada trabajo, así que el segundo solo puede arrancar cuando termine el primero.

Inspecciona el segundo y cancélalo mientras espera.

```bash
scontrol show job "$segundo"
scancel "$segundo"
squeue -u "$USER"
```

Cuando el primero desaparezca de la cola, consulta su salida. Slurm sustituye `%j` por el identificador al crear el archivo.

```bash
cat "cola-${primero}.out"
```

**Comprueba** qué motivo aparecía en la cola y qué hora se registró al inicio y al final. Si pasó el tiempo y el segundo ya había terminado, repite el bloque de envío y cancelación.

## 2. Compara una secuencia con BLAST+

Recuerda que un **FASTA** es un archivo de texto en el que cada secuencia empieza con una cabecera que comienza por `>`, seguida por las letras de la secuencia.

```bash
cat datos/consulta.fasta
head datos/referencias.fasta
cat 02-blast.sbatch
```

> [!IMPORTANT]
> **Participación en el foro**
>
> Revisa el script con extensión `.sbatch`. En él se indica a SLURM qué recursos del clúster vamos a utilizar y qué queremos ejecutar.
>
> Comenta en el foro de discusión qué hace cada una de las líneas del script. Por favor, que cada uno/a comente únicamente una línea, siguiendo el orden en el que aparecen. Así, iremos avanzando línea por línea hasta que hayamos revisado el script al completo.

La **consulta** es la secuencia problema. La **base de referencia** contiene las secuencias con las que la comparas (en este caso sólo dos). La base de datos Ya está indexada con `makeblastdb`. De este modo, `blastn` busca regiones de ADN que se parezcan a la consulta.

```bash
busqueda=$(sbatch --parsable 02-blast.sbatch)
printf 'Búsqueda: %s\n' "$busqueda"
squeue -u "$USER"
```

Con el nodo libre, BLAST puede terminar antes de que veas el trabajo en la cola. Tras salir de la cola, verifica su estado. `COMPLETED` indica que el script terminó correctamente.

```bash
scontrol show job "$busqueda"
cat "blast-${busqueda}.out"
head "resultados/hits-${busqueda}.tsv"
```

Un **TSV** en un fichero en el que se separan sus columnas con tabuladores. Cada fila describe un alineamiento entre una región de la consulta y una región de una referencia.

| Columna | Qué indica |
|---|---|
| `qseqid` | Identificador de la consulta. |
| `sseqid` | Identificador de la referencia alineada. |
| `pident` | Porcentaje de posiciones idénticas dentro del alineamiento. |
| `length` | Longitud del alineamiento en nucleótidos para este ejemplo. |
| `evalue` | Número esperado de coincidencias de esa puntuación o mejor por azar en una búsqueda de ese tamaño. |
| `bitscore` | Puntuación normalizada del alineamiento. Un valor mayor indica un alineamiento de mayor puntuación. |

**Comprueba** que ves una fila con `consulta_docente`, `referencia_objetivo`, **100 % de identidad** y **180 posiciones**. Aquí coincide la consulta completa porque se extrajo de esa referencia. En otros resultados, compara `length` con la longitud de la consulta antes de interpretar un porcentaje alto.

**Busca en el script** dónde se pide una CPU a Slurm y cómo se indica a BLAST que use ese número de hilos.


### 3 Solicita una sesión interactiva

Comprueba primero que estás dentro del HPC simulado y en la carpeta de prácticas:

```bash
whoami
cd ~/practica
sinfo
```

Vamos a solicitar recursos al clúster para trabajar de manera interactiva:

```bash
salloc -J interactivo -p docencia -N 1 -n 1 -t 00:10:00
```

El comando `salloc` permite reservar recursos del clúster. Sus opciones indican:

| Opción | Significado |
|---|---|
| `-J interactivo` | Nombre del trabajo. |
| `-p docencia` | Partición que vamos a utilizar. |
| `-N 1` | Número de nodos solicitados. |
| `-n 1` | Número de tareas solicitadas. |
| `-t 00:10:00` | Tiempo máximo de la reserva. |

Si los recursos están disponibles, Slurm nos concederá la reserva. En caso contrario, tendremos que esperar.

Una vez concedida, ejecuta:

```bash
srun --pty bash
```

Este comando abre una terminal interactiva en el nodo de cálculo utilizando los recursos que acabamos de reservar.

Comprueba los recursos asignados:

```bash
hostname
echo "$SLURM_JOB_ID"
echo "$SLURM_NTASKS"
squeue -u "$USER"
```

Comprueba el identificador de tu trabajo, el número de tareas solicitadas y el estado del trabajo en la cola. Deberías encontrar un trabajo llamado `interactivo` en estado `R` (en ejecución).

Ejecuta comandos en la sesión interactiva.

Ahora puedes ejecutar comandos directamente, sin necesidad de preparar un script con extensión `.sbatch`.

Vamos a trabajar con los archivos FASTA que hemos utilizado en el apartado anterior.

```bash
cd ~/practica
ls -lh datos/
cat datos/consulta.fasta
```

Cuenta el número de secuencias presentes en el archivo de referencias:

```bash
grep -c "^>" datos/referencias.fasta
```

Busca ahora las líneas de la secuencia de consulta que contienen el patrón `ATG`:

```bash
grep "ATG" datos/consulta.fasta
```

Si queremos conocer el número de veces que aparece este patrón, podemos combinar `grep` y `wc` mediante una tubería:

```bash
grep -o "ATG" datos/consulta.fasta | wc -l
```

La opción `-o` de `grep` muestra únicamente cada coincidencia encontrada, mientras que `wc -l` cuenta el número de líneas obtenidas.

**Prueba** a realizar la misma búsqueda utilizando otros patrones, como `TAA`, `TAG` o `TGA`, tanto en el archivo de consulta como en el de referencias.

Mientras realizas estas pruebas, Slurm mantiene reservados los recursos que has solicitado. Puedes comprobarlo en cualquier momento mediante:

```bash
squeue -u "$USER"
```

Una vez que hayas terminado de trabajar, ejecuta lo siguiente para finalizar la sesión interactiva:

```bash
exit
```

Con ello saldrás de la terminal abierta mediante `srun`.

> [!IMPORTANT]
> Recuerda que, mientras mantengas abierta una reserva interactiva, estarás ocupando recursos del clúster, incluso aunque no estés ejecutando ningún comando. Por ello, es importante finalizarla cuando ya no la necesites.

En este momento seguirás dentro de la conexión SSH al HPC simulado, pero ya no tendrás recursos de cálculo reservados.

**Reflexiona:** ¿Qué ventajas y desventajas encuentras en trabajar de manera interactiva frente al envío de trabajos mediante `sbatch`?

## 4. Cierra la sesión y guarda el resultado

Si el prompt empieza por `hpc@`, ejecuta `exit` otra vez para cerrar la sesión SSH. En la terminal de Codespaces, ejecuta `whoami` y comprueba que muestra `alumno`.

Desde la carpeta del repositorio en esa terminal, copia el TSV para poder descargarlo desde el explorador del editor. Sustituye `123` por el identificador de tu trabajo.

```bash
ssh hpc@hpc-local 'cat ~/practica/resultados/hits-123.tsv' > hits.tsv
```

## Si te atascas

| Qué ves | Qué probar |
|---|---|
| `No such file or directory` al abrir un script | Ejecuta `whoami`. Si ves `alumno`, entra con `ssh hpc@hpc-local`. Dentro de la sesión SSH, ejecuta `cd ~/practica`. |
| Una variable de trabajo está vacía | Vuelve a ejecutar su línea de envío y comprueba que `sbatch` no dio un error. |
| La cola está vacía y falta el TSV | Abre `blast-<id>.out` sustituyendo `<id>` por el número del trabajo. El registro puede explicar el fallo. |
| `Load key "/run/aula-ssh/cliente": Permission denied` al copiar el TSV | La clave de SSH pertenece a `alumno`. Si `whoami` muestra `hpc`, ejecuta `exit` y repite la copia desde la terminal de Codespaces como `alumno`. |
| SSH devuelve `Connection refused` o `Permission denied` | Comprueba que Codespaces terminó de arrancar y que estás usando `ssh hpc@hpc-local`. Si persiste, pasa el mensaje al docente. |
| Codespaces indica que no tienes cuota o acceso | Avisa al docente antes de contratar un plan o cambiar la facturación. |
| `sinfo` no conecta o el nodo figura como `down` | Copia el mensaje y pásaselo al docente. |
| `salloc` se queda esperando con el mensaje `queued and waiting for resources` | Pulsa `Ctrl+C` y ejecuta `squeue` y `sinfo`. Si el nodo aparece como `alloc`, hay otro trabajo ocupándolo. Espera a que termine o cancélalo con `scancel ID`, sustituyendo `ID` por el identificador del trabajo. |
| `scancel` devuelve `Access/permission denied` | Comprueba con `squeue` a qué usuario pertenece el trabajo. Si pertenece a `alumno` y estás conectado como `hpc`, sal de la conexión SSH con `exit` y cancela el trabajo desde la terminal de Codespaces. Recuerda volver a conectarte mediante `ssh hpc@hpc-local`. |
| El trabajo aparece en estado `CG` o el nodo en estado `comp` | Slurm está finalizando el trabajo y liberando los recursos. Espera unos segundos y ejecuta nuevamente `sinfo`. Cuando el nodo aparezca como `idle`, podrás solicitar una nueva reserva. |

Guarda los archivos que necesites. En [Tus Codespaces](https://github.com/codespaces), abre el menú de tu entorno y elige **Stop codespace** cuando termines.
