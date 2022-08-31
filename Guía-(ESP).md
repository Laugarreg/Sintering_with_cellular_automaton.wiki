
# Automata Celular

## Directorios y ficheros
Directorios:
- **sistemas**: Contiene los ficheros *'Nombre-del-sistema.dat'* con las matrices de los sistemas empleados como configuración inicial. Al ejecutar el programa principal, en esta carpeta se crea un fichero de imagen *'Nombre-del-sistema.png'* con la representación de la configuración inicial empleada.
-  **gnuplot**: Contiene los ficheros *'Nombre-del-archivo.plt'* para configurar las representaciones de las magnitudes medidas durante la simulación mediante *Gnuplot*.
- **resultados**: Contiene los resultados de las simulaciones (se inicializa vacío). Al ejecutar el autómata, se genera una nueva carpeta cuyo nombre recoge los parámetros empleados en la simulación si esta no existía previamente. En caso de haberse realizado una simulación anterior con el mismo conjunto de parámetros, los ficheros se reescriben.

Ficheros:
- **Automata.f90**: Código principal del autómata celular en *Fortran90*.
- **global_var_automata.f90**: Módulo en *Fortran90*  donde se definen las variables y funciones empleadas en el código principal.
- **automata.in**: Fichero de entrada para lectura de los parámetros empleados en la simulación. Los parámetros que se especifican son los siguientes:
	```txt
	Sistema.dat 	!Fichero con la configuracion inicial
	0.6		!Densidad (solo sirve si el fichero de configuración = aleatorio)
	500		!Tamaño del sistema
	0.35		!Temperatura
	0.01 		!Coeficiente para el crecimiento de masa
	0.01		!Coeficiente para la reducción de masa
	0.01		!Criterio de variación energética para el estado final
	200		!Número de iteraciones para promedio
	5000		!Número de interaciones minimas
	2		!Número de fases
	0		!Energía de interfase: vacío-vacío
	1		!Energía de interfase: vacío-materia
	0		!Energía de interfase: materia-materia
	```


## Compilación y ejecución
Para realizar la simulación es necesario compilar primero el módulo de variables (**global_var_automata.f90**) y, a continuación, el programa principal (**Automata.f90**). Usando el compilador *GFortran*, la compilación se realiza con los comandos siguientes:
``` 
>> gfortran -c global_var_automata.f90
>> gfortran global_var_automata.o -O3 Automata.f90 -o run
```
Para ejecutar el programa tras la compilación:
``` 
>> ./run
```


## Módulo
El módulo **global_var_automata.f90** declara todas las variables empleadas en la simulación del autómata celular, además de las funciones relacionadas con el cálculo de la energía del sistema. 

Variables:
```fortran
! PARAMETROS
REAL(8), PARAMETER :: pi = 3.1415926535897932384626

! VARIABLES DE CARACTERES
CHARACTER(len=50) :: system_filename	! Fichero con el estado inicial
CHARACTER(len=800) :: cwd	! Directorio con los ficheros .f90
CHARACTER(len=800) :: save_dir 	! Directorio para salvar los resultados

! VARIABLES ENTERAS
INTEGER :: n_mat	! Tamaño del sistema (matriz n_mat x n_mat)
INTEGER :: n_phases	! Número de fases
INTEGER :: masa		! Número de celdas ocupadas por materia
INTEGER :: iter		! Iteración actual
INTEGER :: iter_prom	! Número de iteraciones para promedio energético
INTEGER :: iter_min	! Número de iteraciones mínimas

! VARIABLES REALES
REAL(8) :: densidad	! Densidad para iniciar con configuración aleatoria
REAL(8) :: T		! Temperatura
REAL(8) :: alpha_mas	! Coeficiente para pesar el aumento de masa
REAL(8) :: alpha_menos	! Coeficiente para pesar la disminución de masa
REAL(8) :: crit_end	! Criterio de energía para el estado de equilibrio
REAL(8) :: E_inicial	! Energía incial (antes de evolucionar)
REAL(8) :: E_final	! Energía final (tras evolucionar)
REAL(8) :: E_1		! Energía 1 para el criterio de equilibrio
REAL(8) :: E_2		! Energía 2 para el criterio de equilibrio
REAL(8) :: delta_E_rel	! Variación de energía relativa en la evolución
REAL(8) :: mov		! Movilidad
REAL(8) :: porosidad	! Porosidad
REAL(8) :: E_minima 	! Energía superficial mínima

! VARIABLES ARRAYS
REAL(8), DIMENSION(:,:), ALLOCATABLE :: kp		! Energías de enlace por cada pareja de fases
INTEGER, DIMENSION(:,:), ALLOCATABLE :: mat		! Sistema (matriz con los identificadores de cada fase)
INTEGER, DIMENSION(:,:), ALLOCATABLE :: mat_prom	! Sistema promedio
REAL(8), DIMENSION(:), ALLOCATABLE :: ener_prom		! Energías para promedio
```

Funciones:
- **KRON (i_ind, j_ind)**: Selecciona la energía de interfase correspondiente a la pareja de celdas en contacto *i_ind* y *j_ind*.
- **ENERGIA (i_cell, j_cell, tipo)**: Calcula la energía de la celda de evolución 2x2 que tiene en la esquina superior izquierda la celda *i_cell*, *j_cell*. La variable de entrada *tipo* identifica la configuración de la materia dentro de la celda 2x2.
- **E_TOTAL ()**: Calcula la energía total del sistema a partir de las energías de interfase entre todas las parejas de celdas en contacto.

## Código principal y subrutinas


### Subrutina: *LECTURA_INPUTS*
Se cargan los parámetros de entrada de la simulación a partir del fichero de entrada <code>automata.in</code>.

### Subrutina: *DEFINE_PATH*
Se crea la carpeta donde se almacenan los resultados de la simulación, cuyo nombre hace referencia a algunos de los parametros de entrada. Además, se abren los ficheros que registran la evolución de las magnitudes de interés: <code>energía.dat</code>, <code>movilidad.dat</code>, <code>porosidad.dat</code>, <code>energia-promedio.dat</code>, <code>energia-minima.dat</code>, <code>masa.dat</code> y <code>energia-especifica.dat</code>.

### Subrutina: *INICIALIZAR*
Se dimensionan y se inicializan los valores de las variables que intervienen en la simulación. 

Si en el archivo de entrada <code>automata.in</code>, el nombre del fichero de configuración inicial toma el valor <code>aleatorio</code>, entonces se ejecuta la subrutina **CONF_ALEATORIA**. En caso contrario, se lee el estado inicial a partir del fichero con el nombre especificado.

### Subrutina: *CONF_ALEATORIA*
Se genera una configuración inicial aleatoria rellenando las celdas de la matriz de tamaño <code>n_mat</code> hasta alcanzar la densidad establecida en el fichero de entrada <code>automata.in</code>.

### Subrutina: *EVOLUCION*
Se definen los grupos de *2x2* celdas para la evolución del sistema en cada iteración. Al recorrer estas celdas *2x2* se calcula el número de ocupación (número de celdas con materia que contiene),  y en función de este, se ejecutan las subrutinas **R0**, **R1**, **R2**, **R3** y **R4** correspondientes.

Tras evolucionar el sistema, se calcula la movilidad y se actualiza la matriz del sistema.

### Subrutinas: *R0*, *R1*, *R2*, *R3* y *R4*

### Subrutina: *VISUALIZACION_CONF_FINAL*
Se genera el fichero <code> data-volcado.dat</code> que almacena la configuración final del sistema tras la simulación y se lanza el fichero <code> gnuplot/volcado.plt</code> para su representación.

### Subrutina: *VISUALIZACION_MAGNITUDES*
Se lanza los ficheros <code> gnuplot/energía.plt</code>, <code> gnuplot/movilidad.plt</code>, <code> gnuplot/masa.plt</code>, <code> gnuplot/energia-especifica.plt</code> y <code> gnuplot/porosidad.plt</code> para la representación de la evolución de las magnitudes correspondientes a lo largo de la simulación.