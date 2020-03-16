Para los usuarios linux:
1. En la consola ejecutar el script **sh dependenciesSetup.sh**, esto nos instalará todos los paquetes que necesitaremos para levantar el proyecto.
2. Ejecutar el comando **cp .env.example .env**
3. Por ultimo un **./start** para levantar al comandante junto a los containers de docker.

Para los usuarios windows:
1. situarse en la carpeta packages/website
2. ejecutar 'yarn install'
3. ejecutar 'yarn start'
ADVERTENCIA, esto solo levantará una parte del sitio, la api no funcionará por lo que puede haber errores cuando se solicitan datos