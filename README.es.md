<p align="center">
  <a href="https://www.aitechspain.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
      <img src="assets/logo.png" alt="AI Tech Spain" width="220">
    </picture>
  </a>
</p>

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

# Top de skills de AI Tech Spain

**Tu agente de IA, siempre al día de las mejores skills para desarrollar software.**

Hay miles de skills para agentes de programación. Con esta, tu agente consulta el **top 10 de cada categoría**, elegido cada semana por el equipo de [AI Tech Spain](https://www.aitechspain.com), y te recomienda la que encaja con lo que estás haciendo.

> *El top 3 de SEO, la mejor skill para depurar o todas las de DevOps: solo tienes que pedirlo.*

- **Al día**: consulta la selección vigente cada vez que preguntas. No hay que actualizar nada.
- **Con criterio humano**: una persona de nuestro equipo revisa, testea y aprueba cada skill.
- **Sin configuración**: no necesita claves, registro ni servidor MCP.
- **Gratis y abierta**: funciona con Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI y otros agentes compatibles con skills.

👉 **[Ver el top en la web](https://mcp.aitechspain.com)**

## Instalación

En la carpeta de tu proyecto:

```bash
npx skills add miguellou/top-skills-aitechspain-skill
```

Para tenerla en todos tus proyectos, añade `--global`.

¿Prefieres hacerlo a mano? Copia la carpeta [`skills/top-skills-aitechspain`](skills/top-skills-aitechspain) en la carpeta de skills de tu agente; en Claude Code es `.claude/skills/`.

## Cómo se usa

Pregunta con tus palabras. Por ejemplo:

> ¿Qué skill me recomiendas para revisar código?

> Dame el top 3 de skills de SEO y dime cuáles encajan con este proyecto.

> Busca las mejores skills para PostgreSQL e instala la que te confirme.

> Mira este repositorio y proponme una skill para pruebas, otra para seguridad y otra para CI/CD.

Tu agente consulta el top, compara las opciones con tu proyecto y te explica su recomendación. Si quieres instalar alguna, le pedimos que antes la lea, te cuente qué hace y espere tu confirmación.

### Qué cubre

14 categorías; las más amplias se dividen en subcategorías, cada una con su propio top 10:

| Categoría | Subcategorías |
|---|---|
| **Arquitectura, diseño y planificación** | Planificación y especificaciones · Arquitectura y diseño técnico |
| **Escritura, refactorización y migración** | Desarrollo web y frontend · Backend, APIs y lenguajes · Apps móviles y de escritorio · Refactorización y migración |
| **Depuración y calidad (QA)** | Pruebas y automatización · Depuración · Revisión de código |
| **DevOps, cloud e infraestructura** | CI/CD, contenedores y Kubernetes · Cloud e infraestructura como código · Git, ramas y versiones |
| **Seguridad** | Código seguro y auditoría · Pentesting y respuesta a incidentes |
| **UX/UI** | Diseño de interfaces · Sistemas de diseño y accesibilidad · Animación, 3D y gráficos web |
| **Bases de datos y rendimiento** | Bases de datos · Rendimiento y optimización |
| **Agentes, MCP y contexto** | Agentes, MCP y creación de skills · Memoria y contexto · Navegador y datos web |
| **Gobernanza y guardarraíles** | – |
| **Documentación** | – |
| **SEO/GEO** | – |
| **Observabilidad y soporte en producción** | – |
| **Analítica y experimentación** | – |
| **Integraciones con trackers** | – |

## Cómo elegimos las skills

Con criterio humano. Cada semana reunimos candidatas y **una persona de nuestro equipo las revisa, las testea y decide** cuáles entran y en qué orden. Si una lista tiene menos de diez, es porque preferimos una lista corta a una sin probar.

> [!WARNING]
> No aceptamos pagos por aparecer ni por subir puestos. La aprobación no es una auditoría de seguridad: las skills son de terceros y pueden cambiar después de nuestra revisión, así que lee siempre su contenido antes de instalarlas.

[Más sobre cómo elegimos](https://mcp.aitechspain.com/metodologia)

## ¿Usas MCP? Conéctalo directamente

El mismo top está disponible como **servidor MCP público y gratuito**, sin registro. Tu asistente podrá además buscar skills por tarea o tecnología y consultar las novedades de la semana.

**Claude Code**

```bash
claude mcp add --transport http aitechspain-skills https://mcp.aitechspain.com
```

**Codex**

```bash
codex mcp add aitechspain-skills --url https://mcp.aitechspain.com
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "aitechspain-skills": { "url": "https://mcp.aitechspain.com" }
  }
}
```

**Claude, ChatGPT y otros**: añade un conector personalizado, sin autenticación, con la dirección `https://mcp.aitechspain.com`.

👉 **[Instrucciones para cada asistente](https://mcp.aitechspain.com/#conectar)**

| | Skill | MCP |
|---|---|---|
| Ideal para | Agentes de programación | También asistentes de chat, como Claude o ChatGPT |
| Instalación | Un fichero en tu proyecto | Una conexión en tu asistente |
| Búsqueda y novedades de la semana | – | Sí |

Los datos son los mismos: con uno de los dos basta.

## Sobre AI Tech Spain

En [AI Tech Spain](https://www.aitechspain.com) diseñamos, construimos y ponemos en producción **agentes inteligentes, automatizaciones y plataformas de datos** para empresas. Nos ocupamos de todo el recorrido, del primer prototipo al sistema en producción: datos, modelos, infraestructura, seguridad y adopción.

- Agentes y sistemas multiagente
- Automatización inteligente de procesos
- IA generativa y asistentes conectados a tu conocimiento
- Ingeniería de datos, analítica y modelos predictivos

**¿Quieres agentes de IA trabajando en tu empresa?** [Hablemos de tu proyecto](https://www.aitechspain.com/#contacto) o escríbenos a [info@aitechspain.com](mailto:info@aitechspain.com).

## Licencia

[MIT](LICENSE) © 2026 Miguel Lou. Cubre el contenido de este repositorio; las skills del top son de sus autores y tienen su propia licencia.
