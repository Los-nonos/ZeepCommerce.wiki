Para los usuarios linux:
1. en la consola ejecutar el script dependenciesSetup.sh, esto nos instalará todos los paquetes que necesitaremos para levantar el proyecto.
2. una vez que se termine de instalar todo ejecutan el comando 'lerna bootstrap' para instalar todas las dependencias de node.
3. ejecutar el comando cp .env.example .env
4. y por ultimo un ./start para levantar al comandante

Para los usuarios windows:
1. situarse en la carpeta packages/website
2. ejecutar 'yarn install'
3. ejecutar 'yarn start'
ADVERTENCIA, esto solo levantará una parte del sitio, la api no funcionará por lo que puede haber errores cuando se solicitan datos