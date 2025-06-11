¿Necesitas desinstalar un módulo de Odoo y solo tienes acceso a la linea de comandos? Entonces ¡este tip es para ti!

Desinstalar un módulo por consola es útil para limpiar tu base de datos o corregir configuraciones, especialmente en entornos de desarrollo o si sabes exactamente lo que buscas.

Aquí te mostramos cómo hacerlo de forma simple:

Lo primero que debes hacer es ejecutar directamente el archivo odoo-bin como shell

`./odoo-bin shell -d <nombre_de_tu_base_de_datos> -c /etc/odoo/odoo.conf`

Desglosando el comando:

    ./odoo-bin: Es el ejecutable principal de Odoo.

    -c /etc/odoo/odoo.conf: Especifica la ruta a tu archivo de configuración de Odoo. ¡Asegúrate de que esta ruta sea correcta para tu instalación!

    -d <nombre_de_tu_base_de_datos>: Indica la base de datos de Odoo sobre la que quieres operar.

Una vez que haya ejectuado este comando, veras que odoo esta corriendo y además se habilita una consola de python en la cual puedes ejecutar cualquier método o función de odoo. 

Ahora vamos a buscar el módulo que desea desintalar. Para el ejemplo vamos a utilizar el modulo de CRM con el siguiente comando:

`self.env['ir.module.module'].search([('name','=','crm')])`

Si el nombre del módulo es correcto deberás recibir una respuesta con el identificador único para este módulo.
`ir.module.module(49,)`

Finalmente, ejecutamos el metodo button_immediate_uninstall() de la siguiente forma:

`self.env['ir.module.module'].search([('name','=','crm')]).button_immediate_uninstall()`

💡 Tip: Asegúrate de hacer una copia de seguridad de tu base de datos antes de realizar cualquier cambio significativo, ¡más vale prevenir!

¿Te fue útil este #OdooTip? ¡Síguenos para más contenido técnico y soluciones para tu negocio!

#Odoo #Odoo18 #LineadeComandos #AdministracionDeSistemas #DesarrolloWeb #ERP #VentureTechnology #TecnologiaParaNegocios #Desinstalacion #Productividad #PYMESCR