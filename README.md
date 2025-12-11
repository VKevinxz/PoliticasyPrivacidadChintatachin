# Cofradías App - Política de Privacidad

Sitio web estático con la Política de Privacidad y Términos de Servicio para Cofradías App.

## 📁 Estructura

```
cofradias-privacy-policy/
├── index.html        # Política de Privacidad
├── terminos.html     # Términos de Servicio
├── styles.css        # Estilos compartidos
├── vercel.json       # Configuración de Vercel
├── package.json      # Metadata del proyecto
└── README.md         # Este archivo
```

## 🚀 Despliegue en Vercel

### Opción 1: Vercel CLI

1. Instala Vercel CLI si no lo tienes:
   ```bash
   npm i -g vercel
   ```

2. Navega a la carpeta del proyecto:
   ```bash
   cd cofradias-privacy-policy
   ```

3. Despliega:
   ```bash
   vercel
   ```

4. Para producción:
   ```bash
   vercel --prod
   ```

### Opción 2: GitHub + Vercel Dashboard

1. Sube esta carpeta a un repositorio de GitHub
2. Ve a [vercel.com](https://vercel.com)
3. Importa el repositorio
4. Vercel detectará automáticamente que es un sitio estático
5. Haz clic en "Deploy"

## 🔗 URLs

Después del despliegue, podrás acceder a:

- **Política de Privacidad:** `https://tu-proyecto.vercel.app/` o `/privacidad` o `/privacy`
- **Términos de Servicio:** `https://tu-proyecto.vercel.app/terminos` o `/terms`

## 🎨 Personalización

### Cambiar colores
Edita las variables CSS en `styles.css`:

```css
:root {
    --primary-color: #8B4513;      /* Color principal */
    --primary-dark: #654321;        /* Color oscuro */
    --primary-light: #D2691E;       /* Color claro */
    --secondary-color: #F5DEB3;     /* Color secundario */
    /* ... más variables */
}
```

### Actualizar información de contacto
Busca y reemplaza los emails en `index.html` y `terminos.html`:
- `privacidad@cofradiasapp.com`
- `soporte@cofradiasapp.com`

## 📱 Uso en la App Flutter

Para vincular desde tu app Flutter a estas páginas:

```dart
import 'package:url_launcher/url_launcher.dart';

// Abrir Política de Privacidad
void openPrivacyPolicy() async {
  final url = Uri.parse('https://tu-proyecto.vercel.app/privacidad');
  if (await canLaunchUrl(url)) {
    await launchUrl(url, mode: LaunchMode.externalApplication);
  }
}

// Abrir Términos de Servicio
void openTermsOfService() async {
  final url = Uri.parse('https://tu-proyecto.vercel.app/terminos');
  if (await canLaunchUrl(url)) {
    await launchUrl(url, mode: LaunchMode.externalApplication);
  }
}
```

## ✅ Checklist antes de publicar

- [ ] Actualizar emails de contacto
- [ ] Revisar y personalizar el contenido legal según tus necesidades
- [ ] Añadir favicon.png (icono de la app)
- [ ] Verificar que todos los enlaces funcionan
- [ ] Considerar consultar con un abogado para validar el contenido legal

## 📝 Notas

- La Política de Privacidad está adaptada específicamente para una app que usa tracking GPS en segundo plano
- Cumple con RGPD (Reglamento General de Protección de Datos) de la UE
- Menciona específicamente Supabase como backend (ajustar si usas otro servicio)
