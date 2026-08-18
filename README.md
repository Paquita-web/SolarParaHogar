# SolarParaHogar ☀️

Web informativa y herramienta interactiva sobre **autoconsumo solar fotovoltaico en España**: subvenciones por Comunidad Autónoma, precios de mercado 2026, guía técnica (batería virtual, inversores, tipos de paneles), normativa (RD 244/2019) y calculadora de amortización.

Repositorio oficial: [https://github.com/Paquita-web/SolarParaHogar](https://github.com/Paquita-web/SolarParaHogar)

---

## 📋 Estructura del Proyecto

```text
SolarParaHogar/
├── index.html       → Portal completo (SPA semántica con HTML5 / CSS3 / Vanilla JS)
├── ads.txt          → Certificación de vendedor autorizado de Google AdSense
├── robots.txt       → Reglas de rastreo para Googlebot y Mediapartners-Google
├── sitemap.xml      → Mapa del sitio XML para Google Search Console
├── README.md        → Documentación del proyecto
└── .gitignore       → Archivos ignorados por Git
```

---

## 🚀 Despliegue en GitHub Pages

Para publicar este proyecto gratuitamente con **GitHub Pages**:

1. Sube el código a tu repositorio de GitHub:
   ```bash
   git remote add origin https://github.com/Paquita-web/SolarParaHogar.git
   git branch -M main
   git push -u origin main
   ```
2. Ve a tu repositorio en GitHub: **Settings → Pages**.
3. En la sección **Build and deployment → Source**, selecciona **Deploy from a branch**.
4. Elige la rama `main` y la carpeta `/ (root)`.
5. Haz clic en **Save**. Tu sitio estará disponible en:
   `https://paquita-web.github.io/SolarParaHogar/`

---

## 💰 Activación de Google AdSense

Este proyecto ha sido optimizado para ser aprobado por **Google AdSense** al cumplir con:

- **Páginas Legales Obligatorias**: Aviso Legal (LSSI-CE), Política de Privacidad (RGPD) y Política de Cookies.
- **Transparencia y E-E-A-T**: Sección *Sobre Nosotros* y formulario de *Contacto* funcional.
- **Cumplimiento RGPD / LOPDGDD**: Banner y modal interactivas de preferencia de cookies con persistencia.
- **Certificación `ads.txt`**: Archivo de autorización listo para vincular.
- **Datos Estructurados Schema.org**: JSON-LD para `WebSite`, `Organization` y `FAQPage`.

### Pasos para conectar tu cuenta de AdSense tras la aprobación:

1. Edita `ads.txt` y reemplaza `pub-0000000000000000` con tu **ID de editor de Google AdSense** (ej. `pub-1234567890123456`).
2. Edita `index.html` y descomenta el bloque de script en la etiqueta `<head>` sustituyendo `ca-pub-0000000000000000` por tu cliente AdSense real.

---

## 🛠️ Desarrollo Local

No requiere dependencias ni proceso de compilación (*build*). Abre `index.html` directamente en tu navegador o ejecuta cualquier servidor estático:

```bash
# Servidor HTTP local con Python
python -m http.server 8000
# Abrir en navegador: http://localhost:8000
```

---

## 📜 Licencia

Contenido original del proyecto. Libre uso y modificación según los términos del propietario del repositorio.
