 # rclone-commie

  Cliente OAuth personal que usa [rclone](https://rclone.org) para acceder a mi
  propia cuenta de Google Drive desde mi computador (sincronizar y montar
  archivos).

  No es una aplicación pública ni un servicio ofrecido a terceros: solo la uso yo,
  con mi propia cuenta.

  ## Cómo funciona

  - rclone se ejecuta localmente en mi equipo.
  - La autorización se hace con OAuth 2.0 de Google; el token de acceso se guarda
    solo en el archivo de configuración local de rclone (`~/.config/rclone/rclone.conf`).
  - Los archivos viajan directamente entre mi equipo y Google Drive. No hay ningún
    servidor intermedio.

  ## Política de privacidad
  
  - **Datos a los que accede:** los archivos y carpetas de la cuenta de Google Drive
    que se autoriza, con el único fin de listarlos, leerlos, subirlos o modificarlos
    según lo que yo ejecute en rclone.
  - **Almacenamiento:** ningún dato sale del equipo local, salvo hacia los servidores
    de Google. Esta aplicación no tiene backend, base de datos ni analítica.
  - **Compartición:** no se comparte, vende ni transfiere ningún dato a terceros.
  - **Uso de datos de Google:** el uso de la información recibida de las APIs de
    Google cumple la
    [Política de datos de usuario de los servicios de API de Google](https://developers.google.com/terms/api-services-user-data-policy),
    incluidos los requisitos de uso limitado.
  - **Revocar acceso:** en cualquier momento desde
    [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

  ## Términos de servicio

  - Esta aplicación es de uso personal y se ofrece "tal cual", sin garantías.
  - No está destinada a terceros; si alguien la autoriza, lo hace bajo su propia
    responsabilidad.
  - El uso de Google Drive se rige por los
    [Términos de servicio de Google](https://policies.google.com/terms).

  ## Contacto

  Abre un issue en este repositorio: https://github.com/sickSamurai/rclone-commie/issues

  En la consola de Google (proyecto de rclone-commie):
  - Application home page: https://github.com/sickSamurai/rclone-commie
  - Privacy policy link: https://github.com/sickSamurai/rclone-commie#política-de-privacidad
  - Terms of service link: https://github.com/sickSamurai/rclone-commie#términos-de-servicio
  - Authorized domains: github.com
