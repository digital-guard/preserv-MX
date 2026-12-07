<aside>
<table align="right" style="padding: 1em">
<tr><td>Paquete <big><b>pk0002.02</b></big> de <small><a target="_afacodes" title="Jurisdicción" href="https://afa.codes/MX">MX</a></small>
</td></tr>
<tr><td>
Donante: <a rel="external" target="_doador" href="https://www.inegi.org.mx">Instituto Nacional de Estadística y Geografía</a>
<br/>&nbsp; <small>RFC INE0804164Z7</small> • Wikidata <a rel="external" target="_doador" title="Enlace del descriptor Wikidata del donante" href="https://www.wikidata.org/wiki/Q795074">Q795074</a></small><br/>
Licencia <a rel="external" target="_doador" href="https://creativecommons.org/licenses/by-nc/4.0/"><b>CC-BY-NC-4.0</b></a> (by-nc <a title="SHA256 8df4de4807af8aea28c2e525df79be925e746823e5dde0fadab1b94a31576cea.zip" href="https://dl.digital-guard.org/8df4de4807af8aea28c2e525df79be925e746823e5dde0fadab1b94a31576cea.zip"><code>8df4de4...zip</code></a><a title="SHA256 http://web.archive.org/web/20261111215725/https://www.inegi.org.mx/inegi/terminos.html" href="http://web.archive.org/web/20261111215725/https://www.inegi.org.mx/inegi/terminos.html"><code>webarchive</code></a>)<br/>
Obtido via <i>site</i> em <b>06/12/2026</b> por:
<br/>&nbsp; Avaliação técnica: <a rel="external" target="_gitPerson" title="Usuario de Git" href="https://github.com/crebollobr">crebollobr</a>
<br/>&nbsp; Representação institucional: <a rel="external" target="_gitPerson" title="Usuario de" href="https://github.com/ThierryAJean">ThierryAJean</a><br/>
</td></tr>
<tr><td>Camadas: <a title="via" href="#-via"><img src="https://raw.githubusercontent.com/digital-guard/preserv/main/docs/assets/layerIcon-via.png" alt="via" width="20"/></a> <a title="block" href="#-block"><img src="https://raw.githubusercontent.com/digital-guard/preserv/main/docs/assets/layerIcon-block.png" alt="block" width="20"/></a> <a title="nsvia" href="#-nsvia"><img src="https://raw.githubusercontent.com/digital-guard/preserv/main/docs/assets/layerIcon-nsvia.png" alt="nsvia" width="20"/></a> <a title="blockface" href="#-blockface"><img src="https://raw.githubusercontent.com/digital-guard/preserv/main/docs/assets/layerIcon-blockface.png" alt="blockface" width="20"/></a> <a title="geoaddress" href="#-geoaddress"><img src="https://raw.githubusercontent.com/digital-guard/preserv/main/docs/assets/layerIcon-geoaddress.png" alt="geoaddress" width="20"/></a> </td></tr>

</table>
</aside>

<section>

Este repositorio de metadatos describe un paquete de archivos donados al dominio público. Está siendo conservado por Digital Guard: para obtener más detalles, consulte la [documentación sobre el proceso de registro y conservación](https://wiki.addressforall.org/doc/Documentação_Digital-guard).

Nota. Este documento README fue generado por software a partir de la información contenida en el archivo [`make_conf.yaml`](https://git.digital-guard.org/preserv-MX/blob/main/data/_pk0002.02/make_conf.yaml) en este paquete, e información adicional de los catálogos de [donantes](https://git.digital-guard.org/preserv-BR/blob/main/data/donor.csv) y [paquetes](https://git.digital-guard.org/preserv-BR/blob/main/data/donatedPack.csv).

# Capas de datos

Los archivos contienen "capas de datos" temáticas. Los metadatos también describen cómo se evaluó cada capa y cómo se filtraron sus datos de forma estandarizada.

## <img src="https://raw.githubusercontent.com/digital-guard/preserv/main/docs/assets/layerIcon-geoaddress.png" alt="geoaddress" width="20"/> geoaddress

Nombre del archivo: `mx_ne.vrt`<br/>*Descarga* e integridad: [46ff6694d922754e150c8d73fdb74420bdc1a1aafa5a0878e9276d320cc89537.zip](https://dl.digital-guard.org/46ff6694d922754e150c8d73fdb74420bdc1a1aafa5a0878e9276d320cc89537.zip)<br/>Descripción: 794551207536_gpk.zip (vla_ne 2026, nacional)<br/>Tamaño del archivo: 5194502680 bytes (4953.86 <abbr title="mebibyte">MiB</abbr>)<br/>Formato: <br/>SRID: 6372

#### Datos relevantes
* `cve_ent || '.' || identifica` (ref): clave de la entidad + identificador del predio o inmueble (identifica es único solo dentro de la entidad).

* `numext` (hnum): número exterior. Sin número es representado como "SN"; puede traer textos como "Edificio 6MH" o "109-1,2,3".

* `tipovial || ' ' || nomvial` (via): tipo y nombre de la vialidad, en mayúsculas y minúsculas con acentos. Sin nombre es representado como "Sin Referencia".

* `nomasen` (nsvia): nombre del asentamiento (colonia, barrio, fraccionamiento etc.).

* `cp` (postcode): código postal (Servicio Postal Mexicano 2025).

* `nom_mun` (city): nombre del municipio (2476 municipios; nombres repetidos entre entidades, p.ej. Benito Juárez).

#### Otros datos relevantes
* `tipoasen`: tipo del asentamiento (barrio, colonia etc.).
* `cvegeo`: clave geoestadística de la manzana donde está el predio.

## <img src="https://raw.githubusercontent.com/digital-guard/preserv/main/docs/assets/layerIcon-block.png" alt="block" width="20"/> block

Nombre del archivo: `mx_m.vrt`<br/>*Descarga* e integridad: [46ff6694d922754e150c8d73fdb74420bdc1a1aafa5a0878e9276d320cc89537.zip](https://dl.digital-guard.org/46ff6694d922754e150c8d73fdb74420bdc1a1aafa5a0878e9276d320cc89537.zip)<br/>Descripción: 794551207536_gpk.zip (vla_ne 2026, nacional)<br/>Tamaño del archivo: 5194502680 bytes (4953.86 <abbr title="mebibyte">MiB</abbr>)<br/>Formato: <br/>SRID: 6372

#### Datos relevantes
* `cvegeo` (ref): clave geoestadística INEGI de la manzana.

## <img src="https://raw.githubusercontent.com/digital-guard/preserv/main/docs/assets/layerIcon-blockface.png" alt="blockface" width="20"/> blockface

Nombre del archivo: `mx_fm.vrt`<br/>*Descarga* e integridad: [46ff6694d922754e150c8d73fdb74420bdc1a1aafa5a0878e9276d320cc89537.zip](https://dl.digital-guard.org/46ff6694d922754e150c8d73fdb74420bdc1a1aafa5a0878e9276d320cc89537.zip)<br/>Descripción: 794551207536_gpk.zip (vla_ne 2026, nacional)<br/>Tamaño del archivo: 5194502680 bytes (4953.86 <abbr title="mebibyte">MiB</abbr>)<br/>Formato: <br/>SRID: 6372

#### Datos relevantes
* `cvegeo` (ref): clave geoestadística del frente (manzana + cveft).

## <img src="https://raw.githubusercontent.com/digital-guard/preserv/main/docs/assets/layerIcon-nsvia.png" alt="nsvia" width="20"/> nsvia

Nombre del archivo: `mx_l.vrt`<br/>*Descarga* e integridad: [46ff6694d922754e150c8d73fdb74420bdc1a1aafa5a0878e9276d320cc89537.zip](https://dl.digital-guard.org/46ff6694d922754e150c8d73fdb74420bdc1a1aafa5a0878e9276d320cc89537.zip)<br/>Descripción: 794551207536_gpk.zip (vla_ne 2026, nacional)<br/>Tamaño del archivo: 5194502680 bytes (4953.86 <abbr title="mebibyte">MiB</abbr>)<br/>Formato: <br/>SRID: 6372

#### Datos relevantes
* `nomgeo` (nsvia): nombre de la localidad geoestadística (urbana o rural amanzanada).

* `cvegeo` (ref): clave geoestadística de la localidad (entidad + municipio + localidad).

#### Otros datos relevantes
* `ambito`: Urbana o Rural.

## <img src="https://raw.githubusercontent.com/digital-guard/preserv/main/docs/assets/layerIcon-via.png" alt="via" width="20"/> via

Nombre del archivo: `mx_e.vrt`<br/>*Descarga* e integridad: [46ff6694d922754e150c8d73fdb74420bdc1a1aafa5a0878e9276d320cc89537.zip](https://dl.digital-guard.org/46ff6694d922754e150c8d73fdb74420bdc1a1aafa5a0878e9276d320cc89537.zip)<br/>Descripción: 794551207536_gpk.zip (vla_ne 2026, nacional)<br/>Tamaño del archivo: 5194502680 bytes (4953.86 <abbr title="mebibyte">MiB</abbr>)<br/>Formato: <br/>SRID: 6372

#### Datos relevantes
* `cvegeo` (ref): clave geoestadística del segmento de vialidad (localidad + cvevial + cveseg).

* `tipovial || ' ' || nomvial` (via): tipo y nombre de la vialidad. Sin nombre es representado como "Sin Referencia".

# Evidencia de prueba
<img src="aguascalientes-bruto.png" width="400"/>

</section>
<section>

# Reproducibilidad

Consulte los detalles en [reproducibility.sh](https://git.digital-guard.org/preserv-MX/blob/main/data/_pk0002.02/reproducibility.sh).

</section>


