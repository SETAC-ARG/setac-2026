# Registro y Control de Botones, Enlaces y Estados (Congreso SETAC 2026)

Este documento es la **fuente única de verdad** para consultar qué botones y secciones están actualmente visibles en producción (`index.html`).

**Estado del portal:** 🏁 **MODO CIERRE Y ARCHIVO OFICIAL — COMPLETO** (actualizado el 30/12/2026 con Libro de Resúmenes definitivo con ISBN `978-631-92264-0-9`; foto previa del modo evento etiquetada en Git como `foto-modo-congreso-en-vivo` y respaldada en `backups_produccion/index_backup_pre_cierre_20261220.html`).

---

## 📊 1. Resumen Rápido de Estados

| Estado | Significado | Cantidad |
| :--- | :--- | :---: |
| 🟢 **VISIBLE (PROD)** | Activo y visible en `index.html`. | 10 botones + banner de cierre |
| ✅ **CIERRE COMPLETO** | Certificados públicos + Libro de Resúmenes definitivo con ISBN `978-631-92264-0-9`. | Sin pendientes |

---

## 📋 2. Tabla Maestra de Enlaces y Botones

### A. Cabecera y Mensaje de Cierre
| Bloque / Elemento | ID en Código | Estado | Destino / Enlace | Notas |
| :--- | :--- | :---: | :--- | :--- |
| **Sede Karakachoff** | `meta-venue-link` | 🟢 Visible | Google Maps (Karakachoff UNLP) | Operativo. |
| **Banner de Agradecimiento** | `liveAlert` | 🟢 Visible | Banner institucional celeste | Mensaje de agradecimiento del Comité Organizador. |

---

### B. Accesos Principales (Cierre del Congreso)
| Bloque / Elemento | ID / Archivo | Estado | Destino / Enlace | Notas |
| :--- | :--- | :---: | :--- | :--- |
| **🏅 Certificados del Congreso** | `btnCertificados` | 🟢 Visible (Destacado) | [Google Drive Certificados](https://drive.google.com/drive/folders/1W1m6B75aHpd02tYcWdbizam_hGCUvjy9?usp=sharing) | Botón principal (`btn-primary-highlight`). Acceso público habilitado. |
| **📖 Libro de Resúmenes (PDF)** | `btnLibroResumenes` | 🟢 Visible | `docs/Libro_Resumenes_SETAC_2026_Final.pdf?v=20261230_isbn` | Versión definitiva con ISBN `978-631-92264-0-9` (publicada el 30/12/2026). |
| **📂 Fotos del Congreso** | `btnFotosCongreso` | 🟢 Visible | [Google Drive Fotos](https://drive.google.com/drive/folders/1R2fzSYVZuTL24_2_kIXYKwE_MeXzcJDt?usp=sharing) | Galería colaborativa del congreso. |

---

### C. Programa y Archivo del Congreso
| Bloque / Elemento | ID / Archivo | Estado | Destino / Enlace | Notas |
| :--- | :--- | :---: | :--- | :--- |
| **🔍 Buscador y Programa Interactivo** | `programa.html` | 🟢 Visible | `programa.html?v=20261028_v9` | Consulta histórica por día, sala, autor o título. |
| **🗓️ Cronograma y Primera Vista** | `cronograma_general.html` | 🟢 Visible | `cronograma_general.html?v=20261027_v8` | Cuadrícula general en tabla. |
| **📄 Programa Completo (PDF)** | — | 🟢 Visible | `docs/Programa_Final_Ordenado.pdf?v=20261029_v10` | Descarga del programa oficial completo. |

---

### D. Contacto y Comunidad
| Bloque / Elemento | ID en Código | Estado | Destino Actual | Notas |
| :--- | :--- | :---: | :--- | :--- |
| **✉️ Mail Oficial del Congreso** | `secretariaEmailCard` | 🟢 Visible | `mailto:setaclaplata2026@gmail.com` | Consultas y correcciones de certificados. |
| **🌐 Sitio Web Oficial** | — | 🟢 Visible | `https://setacargentina.setac.org/congreso2026` | Información institucional SETAC. |
| **📸 Instagram Oficial** | — | 🟢 Visible | `https://instagram.com/setacarg` | Fotos, recuerdos y novedades. |
| **💬 WhatsApp Estudiantes** | — | 🟢 Visible | Grupo de WhatsApp oficial | Comunidad estudiantil. |

---

### E. Elementos Retirados al Pasar a Modo Cierre (20/12/2026)
* Avisos en vivo de acreditaciones/pósters/salas (reemplazados por banner de cierre).
* Tarjeta WiFi (`Centro-Convenciones`).
* Registro e Inscripción (`registro.html`).
* Actividades Sociales: Foto del Congreso (Maps Rectorado), Pincha Debate y Cena de Camaradería (`cena.html`).
* Actividades SETAC Argentina: Asamblea de Estudiantes y Asamblea General SETAC ARG.
* Encuestas: Encuesta DE&I y ¿Nos ayudás con SETAC Argentina?
