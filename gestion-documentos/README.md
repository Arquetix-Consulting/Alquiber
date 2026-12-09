# Gestión de documentos – Alquiber

> **App:** Power Apps – *Gestión de documentos*
> **Acceso:** [Gestión de documentos activo](https://alquiber.crm4.dynamics.com/main.aspx?appid=da07249e-e370-f111-ab0e-002248997729&pagetype=entitylist&etn=arqt_gestiondedocumentos&viewid=cad9b2f9-77fa-479a-8686-4ca5177e81fa&viewType=1039)
> **Flujo de reproceso:** `PROCESAR DOCUMENTOS PENDIENTES VN -MASIVO`

---

## 1. Vista Gestión de documentos

![Vista Gestión de documentos activo](imagenes/vista-gestion-documentos.png)

En esta vista se cargan **todos los documentos** de los vehículos. Por cada documento se ve, entre otros datos, la matrícula, el VIN, el tipo de documento, el **Estado de registro** (*Pendiente*, *Completado*, *Con Error*) y la columna **Información**, con el resultado del proceso.

## 2. Tipos de documento

![Tipos de documento](imagenes/tipos-documento.png)

Se cargan todos los tipos de documento, entre ellos:

- COC
- Informe ITV
- Permiso de circulación
- Ficha técnica
- Certificado de conformidad
- Certificado de aislamiento
- ATP
- Ficha de características
- Revisiones periódicas
- Ficha Técnica y Permiso de circulación

---

## 3. Documentos con error: cómo reprocesarlos

Cuando un documento no se procesa bien, queda con **Estado de registro = Con Error** y el motivo aparece en **Información**. Por ejemplo:

![Error: un control de la página no ha sido cargado](imagenes/error-control-pagina.png)

> `ERROR: UN CONTROL DE LA PAGINA NO HA SIDO CARGADO - FAVOR REENVIAR`

Este error significa que la página no terminó de cargar mientras el robot procesaba el documento. El documento en sí está bien; solo hay que **volver a enviarlo**.

### Pasos

1. Abrir la vista [Gestión de documentos activo](https://alquiber.crm4.dynamics.com/main.aspx?appid=da07249e-e370-f111-ab0e-002248997729&pagetype=entitylist&etn=arqt_gestiondedocumentos&viewid=cad9b2f9-77fa-479a-8686-4ca5177e81fa&viewType=1039).
2. Filtrar **Estado de registro = Con Error** para localizar los documentos con este error.
3. Cambiar el **Estado de registro** de esos documentos a **Pendiente** y guardar.
4. Ir a Power Automate y ejecutar el flujo **PROCESAR DOCUMENTOS PENDIENTES VN -MASIVO** (botón ▷ *Ejecutar*).

   ![Flujo PROCESAR DOCUMENTOS PENDIENTES -MASIVO](imagenes/flujo-procesar-pendientes.png)

5. Al terminar, comprobar en la vista que los documentos han pasado a **Completado**. Si vuelven a quedar **Con Error**, revisar el mensaje de la columna **Información**.

> ℹ️ El flujo está **programado** (*Scheduled*), así que los documentos en *Pendiente* también se procesarán en su siguiente ejecución automática. Ejecutarlo a mano solo sirve para no tener que esperar.
