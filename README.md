# PracticaCalificada3-CC3S2
# Proyecto 6: Observabilidad SCRUM

Para este proyecto me encargué de crear el dashboard de acuerdo a los snapshots obtenidos del proyecto kanban respectivo y así poder tener una muestra de métricas más entendible y ordenada.

# Sprint 1
Me encargué de crear y preparar el entorno del Kanban Project junto con los issues correspondientes de acuerdo al Sprint 1 y luego hice un Makefile básico con los job run, clean, tools.

# Sprint 2
En este sprint cree los scripts [app_fastapi.py](src/app_fastapi.py), [app_streamlit.py](src/app_streamlit.py) y [metrics.py](src/metrics.py) el cual tenia como objetivo leer los snapshots creados y mostrarlos en una interfaz web señalando los campos creados en los issues además de la suma de estimates totales, etc.
Además de eso me encargué de crear las pruebas unitarias del extractor de métricas, por lo que cree el script [test_extractor.py](test/test_extractor.py) donde haciendo uso de [conftest.py](test/conftest.py) para así generar pruebas unitarias básicas con patrones parametrice y usando fixture para así probar distintos casos en el caso de parametrize y tener datos ya definidos con el fixture.

# Sprint 3
Para esta parte lo que me encargué fue de crear las pruebas unitarias del script **forecast.py** generado por mi compañero Yorklin Lazaro, las cuales según la rúbrica se crearon pruebas básicas y para terminar con la automatización, se terminó la creación del [Makefile](src/Makefile) sobre el cual generaremos todas las tareas necesarias para probar todo el proyecto sin la necesidad de escribir tanto código, por lo que creamos los jobs build que se encarga de preparar el entorno y el job run que se basa en desplegar todo el proyecto para verificar su correcto funcionamiento.
Por último, cree el pipeline CI/CD que se encargó de ejecutar las pruebas unitarias, preparación de entorno y ejecución del proyecto para asegurar el correcto funcionamiento antes de unir los cambios a la rama main.


# Ejecución
Para probar el proyecto lo primero que se necesita es clonar el repositorio:
```bash
git clone https://github.com/Grupo2-CC3S2/Practica_Calificada_3-CC3S2.git
```

y luego ejecutar
```bash
# Preparar entorno
make build

# Ejecutar el proyecto
make run
```

Y con eso ya terminariamos la ejecución del proyecto ya que el make run se encarga de levantar el servidor, cerrarlo y además ejecuta las pruebas unitarias creadas.

En caso se quiera mantener más tiempo el servidor podriamos ejecutar
```bash
make display
```

Y con eso levantamos el servidor streamlit para generar el dashboard de las métricas del proyecto


