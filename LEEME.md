# Plugin de AdSpace para Claude

Tres formas de conectar AdSpace con un asistente. Las tres usan el mismo servidor y piden tu permiso en una página de AdSpace.

## 1. Como conector (Claude en la web, escritorio y celular)
Configuración → Conectores → Agregar conector personalizado → `https://marketing.adversestudio.com/api/mcp.php`

## 2. Como plugin (Claude Code)
Desde `claude` en una terminal, apuntando a esta carpeta:

    /plugin marketplace add "C:\Users\jorge\Claude Code\Uncensored model launcher for Claude Code\adspace-plugin"
    /plugin install adspace@adverse-studio

Instala el conector y una skill que le explica a Claude cómo usar AdSpace. Para compartirlo con el equipo, sube esta carpeta a un repositorio y agrégalo con `/plugin marketplace add jorgeadverse/adspace-plugin`.

## 3. En ChatGPT
En sus conectores personalizados (modo desarrollador), con la misma dirección del punto 1.

Para quitar un acceso: AdSpace → Configuración → Asistentes.

## Qué puede hacer (versión 1.1)
- **Clientes**: crear, cargar el manual de marca, conectar sus páginas y vincular su cuenta publicitaria.
- **Trabajo del día**: estrategias, piezas y guiones, campañas, publicaciones (como borrador), tareas, planes, BTL, metas, audiencias, competidores, presupuestos, prospectos, propuestas y cobros.
- **Lectura**: métricas por mes (con filtro por cuenta), pauta de Meta, Analytics y Search Console, redes, comentarios, palabras clave, enlaces y auditoría SEO de una página.
- **No hace**: programar ni publicar en redes, responder comentarios, cambiar campañas o presupuestos en las plataformas, conectar servicios ni administrar usuarios.

Si ya tenías el conector agregado, quítalo y vuelve a agregarlo (o reinicia Claude) para que aparezcan las herramientas nuevas. Con el plugin: `/plugin update adspace@adverse-studio`.
