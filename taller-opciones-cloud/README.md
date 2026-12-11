# Taller 01 — Opciones cloud para un asistente jurídico

## 1. Integrantes y grupo

- **Grupo:** 04
- **Zack Rodriguez**
- **Samantha Velez**
- **Wendy Pañora**

## 2. Descripción del proyecto

El proyecto compara cinco alternativas para ofrecer un asistente de inteligencia artificial a la Asesoría Jurídica del GAD Valle Andino, entidad ficticia: compra de equipos, IaaS, PaaS, SaaS por tokens y SaaS por usuario. Se calcula el costo total de propiedad (TCO) a tres años y se ponderan factores de protección de datos, control, dependencia, disponibilidad, latencia, seguridad y operación.

## 3. Estructura de la carpeta

- `README.md`: documentación y resultados.
- `taller-opciones-cloud.xlsx`: supuestos, cotizaciones, TCO, sensibilidad y matriz no monetaria.
- `informe/informe-opciones-cloud.pdf`: informe de resultados del grupo.
- `BITACORA.md`: dificultad encontrada y solución aplicada.

## 4. Opciones cotizadas

| Opción | Proveedor | Producto | Precio | Unidad | Enlace | Fecha |
|---|---|---|---:|---|---|---|
| Compra | Servidores Ecuador | Paquete Ryzen 9 9950X, 128 GB RAM, 4 TB NVMe y RTX 5090 32 GB | 13,750 | USD, una vez | [Catálogo](https://servidores.ec/shop-2/) | 2026-12-10 |
| Compra | TECNOVO | UPS Forza SL-1501UL | 215 | USD, una vez | [Producto](https://www.tecnovo.com.ec/shop/proteccion-electrica-forza-30/upsforza-sl1501ul1-1963) | 2026-12-10 |
| Compra | TECNOVO | WD Black 2 TB | 175 | USD, una vez | [Producto](https://www.tecnovo.com.ec/shop/componentes-almacenamiento-104/discowd-2tb1-1825) | 2026-12-10 |
| Compra | Servidores Ecuador | Garantía extendida a 5 años | Pendiente | USD, una vez | [Catálogo](https://servidores.ec/shop-2/) | 2026-12-10 |
| IaaS | AWS | EC2 g6.8xlarge, Linux, us-east-1 | 2.0144 | USD/h (estimación externa) | [Referencia](https://beamreach.ai/tools/instances/aws/g6.8xlarge.html) | 2026-12-10 |
| IaaS | AWS | EBS gp3, 1 TiB | 0.08 | USD/GB-mes | [AWS EBS](https://aws.amazon.com/ebs/pricing/) | 2026-12-10 |
| IaaS | AWS | EBS snapshots, 1,500 GB | 0.05 | USD/GB-mes | [AWS EBS](https://aws.amazon.com/ebs/pricing/) | 2026-12-10 |
| IaaS | AWS | Data transfer out, 50 GB/mes | 0 | USD (franquicia) | [FAQ AWS](https://aws.amazon.com/about-aws/global-infrastructure/global-network/faqs/) | 2026-12-10 |
| PaaS | AWS SageMaker | Endpoint `ml.g6.8xlarge`, us-east-1 | 2.518 | USD/h (estimación externa) | [Holori](https://calculator.holori.com/aws/sagemaker/ml.g6.8xlarge) | 2026-12-10 |
| PaaS | AWS | Almacenamiento gp3, 1 TiB (supuesto) | 0.08 | USD/GB-mes | [AWS EBS](https://aws.amazon.com/ebs/pricing/) | 2026-12-10 |
| PaaS | AWS | Snapshots, 1,500 GB (supuesto) | 0.05 | USD/GB-mes | [AWS EBS](https://aws.amazon.com/ebs/pricing/) | 2026-12-10 |
| SaaS A | OpenAI | API GPT-6 Luna estándar, entrada | 0.10 | USD/millón de tokens | [Precio oficial](https://developers.openai.com/api/docs/pricing/) | 2026-12-10 |
| SaaS A | OpenAI | API GPT-6 Luna estándar, salida | 0.50 | USD/millón de tokens | [Precio oficial](https://developers.openai.com/api/docs/pricing/) | 2026-12-10 |
| SaaS B | OpenAI | ChatGPT Business Standard, facturación anual | 20 | USD/usuario/mes | [Precio oficial](https://openai.com/business/pricing/) | 2026-12-10 |

**Advertencias de cotización:** la garantía de cinco años no tiene precio público verificable y está excluida del TCO hasta recibir cotización formal. Las tarifas de EC2 y SageMaker son referencias de comparadores, no cotizaciones contractuales ni exportaciones de AWS Pricing Calculator; deben confirmarse en [AWS Pricing Calculator](https://calculator.aws/). Los costos de almacenamiento y snapshots de PaaS son supuestos de comparación y deben validarse según la arquitectura de SageMaker. La transferencia de salida de AWS se modela en $0 porque 50 GB/mes está por debajo de la franquicia global de 100 GB/mes, suponiendo que la cuenta no la consuma con otros servicios ([FAQ AWS](https://aws.amazon.com/about-aws/global-infrastructure/global-network/faqs/)).

## 5. Resultados del TCO a 3 años

Los valores se calculan con las fórmulas de la plantilla y con los supuestos comunes del taller. Incluyen $72,000 de marketing y personal durante los tres años.

| Opción | TCO 3 años | Sin marketing ni personal | Puesto |
|---|---:|---:|---:|
| Compra de equipos | $83,131.94 | $11,131.94 | 3 |
| IaaS | $95,926.29 | $23,926.29 | 4 |
| PaaS | $100,283.73 | $28,283.73 | 5 |
| SaaS A · tokens | $72,266.41 | $266.41 | 1 |
| SaaS B · usuarios | $80,280.00 | $8,280.00 | 2 |

**Alternativa de menor TCO:** SaaS A por tokens. Se usa tarifa estándar de GPT-6 Luna de $0.10/M tokens de entrada y $0.50/M de salida, sin caché. La compra local tiene un pago inicial estimado de $16,261 con IVA; el TCO reconoce 3/5 de depreciación, y el valor contable al final del año 3 es $6,504.40. El costo real de compra será mayor si se agrega la garantía de cinco años y redundancia.

## 6. Sensibilidad

| Escenario | Opción ganadora |
|---|---|
| Base (1 Supuestos) | SaaS A · tokens |
| IaaS y PaaS encendidos 24/7 | SaaS A · tokens |
| El doble de consultas al año | SaaS A · tokens |
| IaaS con compromiso de 1 año | SaaS A · tokens |
| Tarifa eléctrica al doble | SaaS A · tokens |

La ganadora no cambia en ninguno de los escenarios de la plantilla. Encender IaaS/PaaS 24/7 aumenta el cómputo; duplicar consultas duplica el costo variable de la API; el compromiso de un año hace pagar horas no utilizadas; duplicar la tarifa eléctrica afecta solo a compra de equipos. Los resultados completos están en `4 Sensibilidad` del Excel. La duplicación de consultas es una sensibilidad económica y no sustituye una prueba de capacidad.

## 7. Recomendación

Se recomienda **compra de equipos de forma condicionada**, no como una decisión de compra inmediata: es la alternativa que mejor protege la ubicación local de los documentos y el control del modelo en la matriz no monetaria, con TCO calculado de $83,131.94. Frente a SaaS A, el costo adicional calculado es $10,865.53; sin embargo, el importe de compra no incluye una garantía extendida de cinco años ni una arquitectura redundante. La recomendación solo debe ejecutarse después de obtener la cotización formal de garantía, validar la carga real del modelo, dimensionar respaldo/UPS y aprobar un plan de continuidad que permita cumplir el 99% de disponibilidad. SaaS A es la alternativa de menor costo, pero no ejecuta un modelo local y requiere revisión contractual y de protección de datos.

Informe: [`informe/informe-opciones-cloud.pdf`](informe/informe-opciones-cloud.pdf)

## 8. Fuentes y autoevaluación

**Fuentes normativas y técnicas principales**

- [SPDP, Resolución SPDP-SPD-2026-0004-R, art. 20](https://vigente.ec/norma/resolucion-spdp-spd-2026-0004-r/articulo-20) y [art. 23](https://vigente.ec/norma/resolucion-spdp-spd-2026-0004-r/articulo-23).
- [SPDP, Oficio SPDP-IRD-2026-0300-O](https://www.spdp.gob.ec/docs/consultas-absueltas/2026-2/oficio-n-spdp-ird-2026-0300-o/).
- [AWS EC2 SLA](https://aws.amazon.com/compute/sla/) y [SageMaker AI SLA](https://aws.amazon.com/sagemaker/ai/sla/).
- [AWS Local Zones](https://aws.amazon.com/es/about-aws/global-infrastructure/localzones/locations/).
- [ESPOL, estudio de latencia Ecuador–AWS](https://rte.espol.edu.ec/index.php/tecnologica/es/article/download/447/312).
- [OpenAI API pricing](https://developers.openai.com/api/docs/pricing/) y [ChatGPT Business pricing](https://openai.com/business/pricing/).



