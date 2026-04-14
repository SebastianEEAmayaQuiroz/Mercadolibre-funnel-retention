# Mercadolibre-funnel-retention
Análisis de embudo de conversión y retención de usuarios (cohortes D7–D28) para MercadoLibre. SQL + Excel.
[Proyecto 4_ Análisis de embudo y retención para MercadoLibre - Resumen ejecutivo.xlsx](https://github.com/user-attachments/files/26696184/Proyecto.4_.Analisis.de.embudo.y.retencion.para.MercadoLibre.-.Resumen.ejecutivo.xlsx)
# 🛒 Análisis de Embudo y Retención — MercadoLibre

**Herramientas:** SQL · Excel Avanzado  
**Tipo de análisis:** Funnel Analysis · Cohort Retention · Product Analytics  
**Dataset:** `mercadolibre_funnel` + `mercadolibre_retention` · Periodo: 01/01/2025 – 31/08/2025

---

## 🎯 Objetivo de negocio

Evaluar la eficiencia del embudo de conversión de MercadoLibre (desde la primera visita hasta la compra) e identificar en qué etapa se produce la mayor pérdida de usuarios, con análisis por país. Complementariamente, medir la retención de usuarios nuevos en D7, D14, D21 y D28 para detectar oportunidades de mejora en fidelización.

---

## 🔧 Técnicas aplicadas

- **SQL:** consultas de conversión de embudo con tasas entre etapas consecutivas del Macro Journey
- **Análisis de cohortes:** segmentación mensual de usuarios nuevos (cohort = mes de signup) con seguimiento en D7/D14/D21/D28
- **Segmentación geográfica:** tasas de conversión y retención desagregadas por país
- **Análisis de caídas (drop-off):** identificación del cuello de botella crítico en el funnel

---

## 📊 Resultados — Embudo de Conversión (01/01/2025 – 31/08/2025)

| Etapa | Tasa de Conversión | Caída vs etapa anterior |
|---|---|---|
| select_item / select_promotion | 76.90% | — |
| add_to_cart | 11.01% | -65.89% |
| begin_checkout | 4.00% | **-63.67% ← Mayor caída** |
| add_shipping_info | 2.42% | -1.58% |
| add_payment_info | 2.09% | -0.33% |
| **purchase (conversión final)** | **1.25%** | -0.84% |

### Conversión final por país

| País | Conversión Final | Observación |
|---|---|---|
| Uruguay | 4.55% | ✅ Mejor conversión |
| Bolivia | 3.23% | Buena retención post-carrito |
| México | 2.48% | Intermedio |
| Brazil | 0.68% | ⚠️ Peor conversión, alto abandono |

---

## 📊 Resultados — Retención por Cohorte (01/01/2025 – 01/06/2025)

| Cohorte | D7 | D14 | D21 | D28 |
|---|---|---|---|---|
| 2025-01 | 86.2% | 56.2% | 24.1% | 3.0% |
| 2025-03 (mejor) | **87.7%** | 56.8% | 26.6% | **3.0%** |
| 2025-08 (peor) | 70.8% | 29.7% | 7.5% | 0.2% |

### Retención por país

| País | D7 | D14 | D21 | D28 |
|---|---|---|---|---|
| Brazil | **87.2%** | 54.4% | 24.4% | 2.5% |
| México | 86.1% | **55.8%** | **25.5%** | **3.1%** |
| Argentina | 85.1% | 52.3% | 22.5% | 1.8% ⚠️ |

---

## 💡 Insights y recomendaciones accionables

1. **Prioridad crítica:** optimizar la transición `add_to_cart → begin_checkout` (mayor caída: -64%). Implementar A/B testing con one-click checkout, eliminación de pasos obligatorios y recordatorios de carrito abandonado con descuentos o envío gratis. Impacto esperado: elevar la conversión final en 1.5–3 puntos porcentuales.

2. **Retención temprana (D7–D14):** intervenir en las primeras 2 semanas con notificaciones push personalizadas, descuentos en segunda compra y tutoriales de onboarding. Elevar D7 en 5–10% podría aumentar D28 en 3–5% por efecto multiplicador.

3. **Estrategia por país:**
   - **Brazil:** mantener foco en retención larga (D21–D28) con programas de lealtad y cashback.
   - **Argentina y México:** reforzar onboarding D1–D7 con incentivos agresivos para reducir abandono temprano.

---

## 📁 Archivos en este repositorio

```
mercadolibre-funnel-retention/
├── Proyecto_4_Embudo_Retencion_MercadoLibre.xlsx   # Análisis completo con hojas por etapa
└── README.md
```

---

*Proyecto desarrollado durante el Bootcamp de Análisis de Datos (2025) · [@SebastianEEAmayaQuiroz](https://github.com/SebastianEEAmayaQuiroz)*
