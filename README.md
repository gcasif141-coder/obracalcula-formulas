# Fórmulas Técnicas de Construcción y Mediciones (ObraCalcula)

Documentación abierta de referencia con las ecuaciones de cubicaje, dosificación, electricidad, climatización y geometría de cubiertas empleadas en **[ObraCalcula](https://obracalcula.online/)** para obras residenciales y reformas en España y Latinoamérica.

El objetivo de este repositorio es ofrecer un compendio claro, trazable y verificable de fórmulas básicas de obra junto con sus normas técnicas de referencia (`BOE`, `CTE`, `UNE`, `IDAE`, `IMCYC`, `ATEDY` y `CSIC`).

> **Nota técnica:** Los valores y fórmulas de este documento tienen carácter orientativo para estimación de materiales y comprobaciones preliminares. En elementos estructurales, instalaciones eléctricas o proyectos con licencia, el cálculo definitivo corresponde siempre al técnico competente.

---

## Índice de Herramientas Interactivas

| Área | Cálculo | Herramienta en línea |
| :--- | :--- | :--- |
| Obra y estructura | Volumen de hormigón (m³), cemento, áridos y agua | [Calculadora de Hormigón y Concreto](https://obracalcula.online/calculadoras/calculadora-hormigon/) |
| Obra y estructura | Ladrillos, bloques y mortero por m² | [Calculadora de Ladrillos y Mortero](https://obracalcula.online/calculadoras/calculadora-ladrillos-mortero/) |
| Obra y estructura | Pendiente de tejado y rampa (%, grados y faldón) | [Calculadora de Pendiente de Tejado](https://obracalcula.online/calculadoras/calculadora-pendiente-tejado-rampa/) |
| Acabados | Litros y botes de pintura e imprimación | [Calculadora de Pintura](https://obracalcula.online/calculadoras/calculadora-pintura/) |
| Acabados | Cajas de azulejos, cemento cola y juntas | [Calculadora de Azulejos y Porcelánico](https://obracalcula.online/calculadoras/calculadora-azulejos-ceramica/) |
| Acabados | Placas, perfiles, pasta y tornillos (yeso laminado) | [Calculadora de Pladur y Tablaroca](https://obracalcula.online/calculadoras/calculadora-pladur-tablaroca/) |
| Climatización | Frigorías/h, BTU/h, kW y toneladas (TR) | [Calculadora de Frigorías y BTU](https://obracalcula.online/calculadoras/calculadora-frigorias-btu-aire-acondicionado/) |
| Electricidad | Sección de cable en mm² y AWG por caída de tensión | [Calculadora de Sección de Cable](https://obracalcula.online/calculadoras/calculadora-seccion-cable-electrico/) |

---

## 1. Hormigón y Concreto (`m³` y Dosificación)

Referencia interactiva: [obracalcula.online/calculadoras/calculadora-hormigon/](https://obracalcula.online/calculadoras/calculadora-hormigon/)

### Ecuaciones

```text
Volumen prisma (m³)   = Largo (m) × Ancho (m) × Espesor (m)
Volumen pilar (m³)    = π × Radio (m)² × Altura (m)
Volumen fresco (m³)   = Volumen neto × (1 + Merma / 100)
Sacos de cemento      = ceil((Cemento kg/m³ × Volumen fresco) / Peso del saco en kg)
Agua máxima (L)       = Cemento total (kg) × Relación a/c
```

Márgenes habituales de pérdida: `5 %` en encofrados nivelados, `8 %` en soleras sobre zahorra o terreno y `10 %` en zanjas abiertas.

### Dosificaciones orientativas por m³

| Clase | Proporción (vol.) | Cemento (kg/m³) | Arena (m³) | Grava (m³) | Agua (L) | Uso habitual |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| HL 150 (15 MPa) | 1 : 3 : 5 | 210 | 0,50 | 0,82 | 115 | Limpieza de zanjas |
| HM 20 (20 MPa) | 1 : 2,5 : 4 | 275 | 0,48 | 0,78 | 145 | Aceras y soleras |
| HA 25 (25 MPa) | 1 : 2 : 3 | 330 | 0,46 | 0,70 | 165 | Zapatas, losas y garajes |
| HA 30 (30 MPa) | 1 : 1,5 : 2,5 | 385 | 0,43 | 0,66 | 175 | Muros y ambiente marino |

### Estudio comparativo de sobrante por país (25 kg vs 42,5 kg vs 50 kg)

Extracto del estudio publicado en [Sacos de Cemento por País (Tabla de 6 Obras Típicas)](https://obracalcula.online/guias/sacos-cemento-por-pais-tabla-obras-tipicas/):

| Obra típica | Cemento requerido | Sacos 25 kg (ES) | Bolsas 42,5 kg (PE, EC) | Bultos 50 kg (MX, CO, AR) |
| :--- | ---: | :--- | :--- | :--- |
| Solera de garaje (3 × 5 m, 12 cm, H 200) | 583 kg | 24 sacos (sobran 17 kg) | 14 bolsas (sobran 12 kg) | 12 bultos (sobran 17 kg) |
| Losa de terraza (4 × 4 m, 15 cm, H 250) | 882 kg | 36 sacos (sobran 18 kg) | 21 bolsas (sobran 11 kg) | 18 bultos (sobran 18 kg) |
| Acera de acceso (8 × 1 m, 10 cm, H 200) | 259 kg | 11 sacos (sobran 16 kg) | 7 bolsas (sobran 38 kg) | 6 bultos (sobran 41 kg) |
| Base de caseta (2 × 2 m, 10 cm, H 150) | 108 kg | 5 sacos (sobran 17 kg) | 3 bolsas (sobran 20 kg) | 3 bultos (sobran 42 kg) |

*Conclusión práctica:* en obras pequeñas (menos de 400 kg), el redondeo con bultos de 50 kg puede dejar más de 40 kg de cemento sin utilizar.

---

## 2. Ladrillos, Bloques y Mortero

Referencia interactiva: [obracalcula.online/calculadoras/calculadora-ladrillos-mortero/](https://obracalcula.online/calculadoras/calculadora-ladrillos-mortero/)

```text
Piezas/m² (1 hoja)  = 1 / ((Largo pieza + Llaga) × (Alto pieza + Tendel))
Piezas con merma    = ceil(Área neta × Piezas/m² × Hojas × (1 + Merma / 100))
Mortero neto (m³/m²)= Espesor muro − Volumen sólido de piezas por m²
Sacos secos (25 kg) = ceil((Mortero total m³ × 1700 × 1,15) / 25)
```

| Pieza | Espesor | Piezas/m² | Mortero fresco | Sacos 25 kg/m² |
| :--- | :--- | ---: | ---: | ---: |
| Hueco doble (24 × 11,5 × 9 cm) | Tabique 9 cm | 30,5 | 15,0 L/m² | 1,02 (M 5) |
| Perforado métrico (24 × 11,5 × 7 cm) | Medio pie 11,5 cm | 48,5 | 26,5 L/m² | 1,80 (M 7,5) |
| Bloque modular (40 × 20 × 20 cm) | Muro 20 cm | 12,5 | 18,5 L/m² | 1,26 (M 7,5) |

---

## 3. Pintura para Paredes y Techos

Referencia interactiva: [obracalcula.online/calculadoras/calculadora-pintura/](https://obracalcula.online/calculadoras/calculadora-pintura/)

```text
Área paredes (m²)  = Perímetro (m) × Altura libre (m)
Área neta (m²)     = Área paredes + Área techo − Huecos (puertas y ventanas)
Litros de acabado  = (Área neta × Manos × Factor textura / Rendimiento m²·L⁻¹) × (1 + Merma / 100)
Litros de fijador  = (Área neta / Rendimiento sellador) × 1,05
```

- Plástica lavable sobre yeso liso: `10–12 m²/L` por mano (`5–6 m²/L` terminados a 2 capas).
- Sobre gotelé antiguo o textura rugosa: `6–8 m²/L` por mano.
- Fijador acrílico penetrante: `12–15 m²/L` en 1 mano previa.

---

## 4. Azulejos, Gres Porcelánico y Cemento Cola

Referencia interactiva: [obracalcula.online/calculadoras/calculadora-azulejos-ceramica/](https://obracalcula.online/calculadoras/calculadora-azulejos-ceramica/)

```text
Área con merma (m²)   = Área neta × (1 + Merma / 100)
Cajas cerradas        = ceil(Área con merma / m² por caja)
Sacos cola (25 kg)    = ceil((Área neta × Consumo kg/m² × 1,05) / 25)
Pasta de juntas (kg/m²)= ((Largo mm + Ancho mm) / (Largo mm × Ancho mm)) × Espesor mm × Junta mm × 1,6
```

Mermas típicas: `10 %` en colocación recta, `12 %` en baños pequeños o lamas trabadas y `15–18 %` en diagonal o espiga. Para formatos mayores de `30 × 30 cm` o exteriores se recomienda doble encolado con adhesivo `C2TE S1` (`5,8–6,5 kg/m²` con llana de `10 mm`).

---

## 5. Tabiquería Seca (Pladur / Tablaroca / Drywall)

Referencia interactiva: [obracalcula.online/calculadoras/calculadora-pladur-tablaroca/](https://obracalcula.online/calculadoras/calculadora-pladur-tablaroca/)

```text
Superficie neta (S) = (Largo × Alto) − Huecos
Hojas               = ceil((S × Capas × (1 + Merma)) / Área de cada hoja)
Canales (ml)        = (2 × Largo + Perímetro de huecos) × 1,05
Montantes (uds)     = ceil(Largo / Modulación) + 1 + (2 × N.º huecos)
Lana mineral (m²)   = S × 1,05
```

Referencia de modulación: `60 cm` entre ejes para tabiques ligeros hasta `2,70 m`; `40 cm` cuando se alicata cerámica pesada o se superan los `2,70 m`.

---

## 6. Climatización (Frigorías/h, BTU/h, kW y TR)

Referencia interactiva: [obracalcula.online/calculadoras/calculadora-frigorias-btu-aire-acondicionado/](https://obracalcula.online/calculadoras/calculadora-frigorias-btu-aire-acondicionado/)

```text
Carga local (fg/h) = Área (m²) × Altura (m) × Base (fg/m³) × Factor sol × Factor aislamiento
Carga total Q      = Carga local + (Personas × 125) + (Vatios eléctricos × 0,86)
BTU/h              = Q × 3,968
kW térmicos        = Q / 860
Toneladas (TR)     = BTU/h / 12.000
```

| Gama comercial | Frigorías/h | BTU/h | Capacidad (kW) |
| :--- | ---: | ---: | ---: |
| Serie 25 | 2.150 | 9.000 | 2,5 kW |
| Serie 35 (1 TR) | 3.010 | 12.000 | 3,5 kW |
| Serie 50 (1,5 TR) | 4.300–4.470 | 18.000 | 5,0–5,2 kW |
| Serie 71 (2 TR) | 6.020–6.100 | 24.000 | 7,0–7,1 kW |

---

## 7. Sección de Cable Eléctrico (`mm²` y `AWG`)

Referencia interactiva: [obracalcula.online/calculadoras/calculadora-seccion-cable-electrico/](https://obracalcula.online/calculadoras/calculadora-seccion-cable-electrico/)

```text
Intensidad monofásica (A):   I = P (W) / (V × cos φ)
Intensidad trifásica (A):    I = P (W) / (√3 × V × cos φ)
Caída admisible (V):         ΔV = V × (% máximo / 100)
Sección monofásica / CC:     S (mm²) = (2 × L × I × cos φ) / (K × ΔV)
Sección trifásica:           S (mm²) = (√3 × L × I × cos φ) / (K × ΔV)
```

Conductividad `K` en servicio caliente:
- **Cobre:** `K = 48` (PVC, 70 °C) · `K = 44` (XLPE, 90 °C)
- **Aluminio:** `K = 30` (PVC, 70 °C) · `K = 28` (XLPE, 90 °C)

*Límite habitual en circuitos interiores de vivienda:* `3 %` de caída de tensión (REBT ITC BT 19). `L` es siempre la distancia simple de ida en metros.

---

## 8. Pendiente de Tejado y Rampa

Referencia interactiva: [obracalcula.online/calculadoras/calculadora-pendiente-tejado-rampa/](https://obracalcula.online/calculadoras/calculadora-pendiente-tejado-rampa/)

```text
Pendiente (%)      = (H / D) × 100
Ángulo (°)         = arctan(H / D) × (180 / π)
De grados a %      = tan(Ángulo) × 100
Largo faldón (L)   = √(D² + H²)
Área inclinada     = Área en planta × (L / D)
```

Ejemplos rápidos: `30 % = 16,70°` (factor de área `1,044`), `45 % = 24,23°` (`1,097`), `100 % = 45,00°` (`1,414`).

---

## Guías Técnicas y Normativas Relacionadas

- **Catálogo completo de guías:** [obracalcula.online/guias/](https://obracalcula.online/guias/)
- **Tabla de sacos de cemento por país (25 / 42,5 / 50 kg):** [obracalcula.online/guias/sacos-cemento-por-pais-tabla-obras-tipicas/](https://obracalcula.online/guias/sacos-cemento-por-pais-tabla-obras-tipicas/)
- **Guía de mermas y desperdicio por material:** [obracalcula.online/guias/como-calcular-mermas-desperdicio-materiales-obra/](https://obracalcula.online/guias/como-calcular-mermas-desperdicio-materiales-obra/)
- **Secciones de cable y cuadro eléctrico:** [obracalcula.online/guias/secciones-cable-vivienda-cuadro-electrico/](https://obracalcula.online/guias/secciones-cable-vivienda-cuadro-electrico/)

### Fuentes Normativas Oficiales

- **BOE (España):** [Código Estructural — Real Decreto 470/2021](https://www.boe.es/buscar/act.php?id=BOE-A-2021-13681) · [REBT — Real Decreto 842/2002](https://www.boe.es/buscar/act.php?id=BOE-A-2002-18099)
- **CTE (España):** [Código Técnico de la Edificación (DB HE, DB HR, DB HS, DB SE-F, DB SUA)](https://www.codigotecnico.org/)
- **UNE:** [Normalización Española (EN 197, EN 998, EN 12004, EN 13300, EN 14825, HD 60364)](https://www.une.org/)
- **IDAE:** [Instituto para la Diversificación y Ahorro de la Energía](https://www.idae.es/)
- **IMCYC:** [Instituto Mexicano del Cemento y del Concreto](https://www.imcyc.com/)
- **ATEDY:** [Asociación Técnica y Empresarial del Yeso](https://www.atedy.es/)
- **IETcc CSIC:** [Instituto de Ciencias de la Construcción Eduardo Torroja](https://www.ietcc.csic.es/)

---

## Licencia

Documentación publicada con fines educativos y de consulta técnica bajo licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Puedes reutilizar y adaptar estas tablas citando como fuente a [ObraCalcula](https://obracalcula.online/).
