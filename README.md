# Cota del río Paraguay

Simulador **no oficial** de la crecida del río Paraguay en Asunción. Se elige la altura en la regla del puerto, o la cota, y el mapa muestra hasta dónde llegaría el agua.

- Español: `index.html` · Português: `pt.html`
- Fórmula: `cota (msnm) = 54,04 + lectura de la regla`
- Página estática, sin compilación. Para verla en la computadora: `python3 -m http.server`

No sirve para saber si una casa en particular se inunda. Para decisiones de seguridad: https://emergencia.asuncion.gov.py/

## Fuentes y licencia

- **Simulación y lugares:** adaptados de [crecidas-paraguay](https://github.com/marcioadr88/crecidas-paraguay), de marcioadr88, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es). Cambios: textos propios, área rayada, nuevas alturas y sin manchas aisladas a más de 500 m del área inundable.
- **Relieve de origen:** FABDEM V1-2 (Hawker y otros, 2022, Universidad de Bristol), producido con Copernicus WorldDEM-30 © DLR e.V. 2010-2014 y © Airbus Defence and Space GmbH 2014-2018, provisto en el marco de COPERNICUS por la Unión Europea y la ESA; todos los derechos reservados.
- **Carta topográfica:** "Asunción", 1:25.000, serie H941, edición 2, Defense Mapping Agency (EE. UU.), 1978, digitalizada por la Perry-Castañeda Library, Universidad de Texas.
- **Foto satelital:** contiene datos modificados de Copernicus Sentinel-2, 2026.
- **Bibliotecas:** Leaflet (BSD-2) y la letra Overpass (OFL); sus licencias están en `lib/`.

Este sitio y sus datos derivados se distribuyen con la misma licencia, **CC BY-NC-SA 4.0: sin fines comerciales**.
