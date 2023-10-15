[Inventario de pruebas](https://uniandes-my.sharepoint.com/:x:/g/personal/a_racini_uniandes_edu_co/Eb0zUvhDIBVEphljXywhmFkBU8PexRqd7yexYDlnlubEYw?e=htrCmb)
<br>
[Modelo UML de clases](Diagram-de-clases-UML)

| ID | Título      | Descripción | Título de la página | Link | Escenarios de prueba | Responsable |
|----| ----------- | ----------- |----------- | ----------- |  ----------- |   ----------- |
|F001| Crear  Member   |  Crear un miembro   |  Members    |       |<ul><li>PE001</li><li>PE002</li></ul>|Angel|
|F002| Crear tags   |  Crear tags   |  NA    |       |<ul><li>PE003</li><li>PE004</li></ul>|Angel|
|F003| Editar  Member   |  Editar un miembro   |  Members    |       |<ul><li>PE005</li><li>PE006</li></ul>|Angel|
|F004| Editar tag   |  Editar tags   |  tags    |       |<ul><li>PE007</li><li>PE008</li></ul>|Angel|
|F005| Importar  Members   |  Importar miembros desde un csv   | Members    |       |<ul><li>PE009</li><li>PE010</li></ul>|Angel|
|F006|  Crear post   | Como administrador crear quiero crear un nuevo post para poder editarlo y publicarlo.   |  Editor|http://localhost:2369/ghost/#/editor/post/<id_post>|<ul><li>PE011: Correctamente crear un post como draft </li><li>PE012: Crear un post con in título de más de 255 caracteres y guardarlo como draft. </li></ul>|Jairo|
|F007|  Públicar post   |  Como administrador quiero poder publicar un post que este en estado draft en el sitio para compartirlo con los lectores.   |  <Título del post>    | http://localhost:2369/ghost/#/editor/post/<id_post>|<ul><li> PE013: publicar un Post válido </li><li>PE014: Públicar con Facebook card title tag mayor a 300 caracteres, Facebook card description mayor a 500 caracteres y titulo mayor a 255 caracteres</li></ul>|Jairo|
|F008|  Crear página   |  Como administrador quiero crear una página en el sitio para poder editarla y luego publicarla.   |  Editor    | http://localhost:2369/ghost/#/editor/page/<id_pagina>|<ul><li>PEO15:Crear pagina correctamente </li><li>PEO16: Crear pagina con x card titulo mayor a 300 caracteres y cuerpo mayor a 500 </li></ul>|Jairo|
|F009|  públicar página   |  Como administrador quiero publicar un pagina en estado draft para poder compartirla con mi audiencia.   |  <Título de la página>    |  http://localhost:2369/ghost/#/editor/page/<id_pagina>|<ul><li>PEO17:Publicar pagina correctamente</li><li>PEO18:Publicar pagina con metadata title mayor a 300 caracteres y  meta description mayor a 500</li></ul>|Jairo|
|F010|  Registrar miembro   |  Como miembro quiero registrarme en el sitio para poder suscribirme y recibir newsletters.| <Título del sitio>|http://localhost:2369|<ul><li>PEO19: Registarse con datos válidos</li><li>PEO20: Registrar miembro con  email inválido </li></ul>|Jairo|


