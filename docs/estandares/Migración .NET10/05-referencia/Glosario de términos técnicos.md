# Glosario de términos técnicos

# Glosario de términos técnicos

Términos en inglés o muy técnicos que aparecen en la documentación, con su definición en español.  
Los documentos los enlazan con `[término](glosario.md#anchor)` en vez de repetir la explicación cada vez.

> Si agregas un término nuevo aquí, el ancla (`#lo-que-va-despues-del-numeral`) sale del título en  
> minúsculas con guiones — revisa que el link coincida antes de darlo por terminado.

---

## Scanner

Programa que recorre el código, ejecuta el análisis y sube los resultados al servidor SonarQube.  
No es SonarQube en sí — es el cliente que se instala como `dotnet tool` y hace el trabajo de leer el  
código y empaquetar los hallazgos para enviarlos.

## Service connection

Conexión configurada en Azure DevOps (**Project Settings → Service connections**) para que un pipeline  
acceda a un servicio externo — en este caso, el servidor SonarQube — sin exponer credenciales directamente  
en el YAML del pipeline.

## PR (Pull Request)

Solicitud para incorporar los cambios de una rama a otra. Se revisa (código, pruebas, políticas de rama)  
antes de aprobar el merge — es el punto donde se aplican las políticas de rama descritas en  
[3.4 Políticas de rama](../01-metodo/03-montar-el-proyecto.md#34-pol%C3%ADticas-de-rama).

## LOC (Lines of Code)

Líneas de código. Es la unidad con la que SonarQube mide el tamaño de un proyecto para efectos de  
licenciamiento (ver [Anexo A de Análisis de calidad de código](../02-estandares/analisis-de-codigo.md#anexo-a--si-no-existe-ning%C3%BAn-servidor-sonarqube-todav%C3%ADa)) —  
no cuenta líneas en blanco ni comentarios.