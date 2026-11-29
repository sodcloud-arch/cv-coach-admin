# Costos y límites: opciones de modelos IA a $0 adicional para un orquestador multi-agente desatendido

Fecha de investigación: 2026-11-29. Perfil: usuario en Chile con Claude Pro o Max, ChatGPT gratis, PC con GTX 1660 Super 6 GB VRAM + 32 GB RAM (Windows).

Nota de método: en esta sesión cloud no se pudieron abrir directamente ai.google.dev, developers.openai.com, help.openai.com, geminicli.com ni openrouter.ai (bloqueados por la red de la sesión). Para esos proveedores, los datos vienen de resúmenes de búsqueda que citan esas páginas, o de fuentes de terceros. Están marcados donde aplica. Las páginas de Anthropic (code.claude.com, support.claude.com) sí se leyeron completas.

## 1. Suscripción Claude (Pro / Max / Ultra): ¿Claude Code desatendido corre sobre la suscripción sin facturación de API?

### Takeaway
Sí. El CLI (incluido `claude -p` con login de claude.ai), la GitHub Action con `CLAUDE_CODE_OAUTH_TOKEN` y las tareas programadas en la nube (antes "routines") consumen los límites de la suscripción, no la API. El Agent SDK está pensado oficialmente para API key. Anthropic permite usar las credenciales de la propia suscripción en el binario oficial de Claude Code, pero los límites publicados "asumen un uso ordinario e individual", y no permite enrutar credenciales de suscripción a través de productos de terceros. Los límites absolutos (tokens u horas) no se publican, solo multiplicadores relativos.

### Cited Findings
**Estructura de planes (cambió el 30-oct-2026)**
- El 30 de octubre de 2026 se renombraron los planes: "Max 5x" ($100/mes) pasó a ser "Max" y "Max 20x" ($200/mes) pasó a ser "Ultra". Los precios no cambiaron y los suscriptores de Max 20x se migraron solos a Ultra — [The Next Web](https://thenextweb.com/news/claude-ultra-max-plan-rename-five-hour-limit); [BuildMVPFast](https://www.buildmvpfast.com/blog/claude-max-plan-changes-ultra-5-hour-limit-2026)
- Max = $100/mes y da "cinco veces el uso del plan Pro cada cinco horas y cada semana". Además del límite semanal para todos los modelos, tiene un límite semanal separado para modelos Fable. El reset semanal ocurre a una hora fija asignada a cada cuenta (se ve en Settings > Usage). Anthropic puede aplicar otros topes a su discreción — [Claude Help: What is the Max plan?](https://support.claude.com/en/articles/11049741)
- Pro y Max tienen un límite de sesión de 5 horas más un límite semanal. Ultra solo tiene límite semanal: las cuentas Ultra verificadas no tienen límite de 5 horas. Claude (chat) y Claude Code comparten los mismos límites — [Claude Help: Using Claude Code with your Pro or Max plan](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan)
- Según prensa, Ultra incluye 10x el uso semanal de Pro y $200/mes en créditos de API de la plataforma (Max incluye $100). Este dato es de terceros y no se verificó en la página oficial — [resumen de búsqueda sobre el rename; TNW / AICatchup](https://aicatchup.com/news/claude-max-ultra-plan-renaming)
- Los créditos mensuales de API incluidos en Max y Ultra NO se pueden usar en Claude Code ni en las apps de Claude — [Claude Help 11145838](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan)
- Hubo una promoción del 13-may al 13-sep-2026 con +50% en los límites semanales de Claude Code. Desde el 14-sep-2026, los límites semanales de Claude Code quedaron de forma permanente un 25% más altos que antes de la promoción, para Pro, Max, Ultra, Team y Enterprise por asiento. Los límites de 5 horas no cambiaron. La página da solo porcentajes, sin números absolutos — [Claude Help 15910845](https://support.claude.com/en/articles/15910845)
- Las cifras absolutas (horas o tokens por semana) de Pro y Max no aparecen en ninguna fuente oficial. Las guías de terceros que dan cifras reconocen que no están vigentes — [resumen de búsqueda; DataCamp](https://www.datacamp.com/tutorial/claude-code-usage-limits)
- "Wrap-up allowance" (despliegue gradual): si se alcanza el límite de 5 horas a mitad de una respuesta, Claude Code puede terminar el paso actual. En Pro esto aplica como máximo una vez por semana; en Max, cada vez que se toca el límite de 5 horas — [Claude Help 11145838](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan)
- Al alcanzar el límite, Pro puede activar "usage credits" (pago extra). Si la variable de entorno `ANTHROPIC_API_KEY` está definida, Claude Code la usa y cobra como API en vez de consumir la suscripción. Esta es una trampa importante para un orquestador desatendido — [Claude Help 11145838](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan)

**Superficies**
- El CLI de terminal y los IDEs quedan cubiertos por la suscripción después de hacer login con la cuenta de Claude. El artículo de ayuda no menciona explícitamente el modo headless, el Agent SDK ni GitHub Actions — [Claude Help 11145838](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan)
- **GitHub Actions**: el secret `CLAUDE_CODE_OAUTH_TOKEN` es "un token OAuth que autentica con tu suscripción de Claude, disponible en Pro, Max, Ultra, Team y Enterprise", y se genera con `claude setup-token`. "Si autenticas con un token OAuth, las ejecuciones usan tu suscripción de Claude en vez de facturación de API". Los runs además consumen minutos de GitHub Actions. Los workflows con `schedule` (cron) están soportados, pero en repos públicos GitHub desactiva el schedule tras 60 días sin actividad en el repo. Para secrets compartidos en una organización se recomienda API key, porque el token OAuth queda atado a la suscripción de quien lo generó — [Claude Code Docs: GitHub Actions](https://code.claude.com/docs/en/github-actions)
- **Tareas programadas en la nube (ex-routines)**: están en research preview y disponibles en Pro, Max, Ultra, Team y Enterprise. Corren en infraestructura de Anthropic (funcionan con el PC apagado) y admiten triggers por horario, por API (POST) y por eventos de GitHub. "Consumen el uso de la suscripción igual que las sesiones interactivas". Límites horarios aparte: 100 ejecuciones programadas por hora por cuenta; 30 por hora por tarea para "Run now", API fires y relanzar una tarea única. Al alcanzar el límite de la suscripción, sin usage credits los runs se rechazan hasta el reset. `/schedule` requiere login con suscripción claude.ai (no funciona con API key de Console) — [Claude Code Docs: Scheduled tasks](https://code.claude.com/docs/en/routines)
- En el lanzamiento de abril de 2026, los topes diarios eran Pro 5, Max 15 y Team/Enterprise 25 routines por día. La documentación actual (nov-2026) ya no muestra topes diarios por plan, solo los límites horarios de arriba, así que esos topes diarios podrían estar obsoletos — [Claude blog: Introducing routines](https://claude.com/blog/introducing-routines-in-claude-code); contrastado con [Claude Code Docs: Scheduled tasks](https://code.claude.com/docs/en/routines)

**Agent SDK y reglas de automatización**
- Texto del overview del Agent SDK: "Unless previously approved, Anthropic does not allow third party developers to offer claude.ai login or rate limits for their products, including agents built on the Claude Agent SDK. Use the API key authentication methods..." El SDK se rige por los Commercial Terms — [Claude Code Docs: Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
- Página legal: OAuth "está destinado exclusivamente a compradores de planes Free, Pro, Max, Ultra, Team y Enterprise y diseñado para soportar el uso ordinario de Claude Code y otras apps nativas de Anthropic". Los developers que construyen productos (incluido con el Agent SDK) deben usar API key. No se permite enrutar requests con credenciales de Free/Pro/Max/Ultra en nombre de usuarios, ni recolectar o intermediar tokens de sesión. La regla "no impide que un usuario final inicie sesión en el binario sin modificar de Claude Code con su propia suscripción". "Los límites publicitados para Pro, Max y Ultra asumen un uso ordinario e individual de Claude Code y el Agent SDK". Anthropic se reserva el derecho de aplicar estas restricciones "sin aviso previo". Pro, Max y Ultra quedan bajo los Consumer Terms — [Claude Code Docs: Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)
- Para usar el loop de agente desde otros lenguajes, la documentación sugiere correr el CLI como subproceso con `-p --output-format json` — [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)

### Inferences
- Para uso personal, la vía de menor riesgo es: el binario oficial `claude` (headless `claude -p`) sobre el PC propio, la GitHub Action con `CLAUDE_CODE_OAUTH_TOKEN` o las tareas programadas en la nube. Las tres consumen la suscripción. Usar el Agent SDK con OAuth de suscripción queda en zona gris: la documentación lo menciona al hablar de "uso ordinario e individual", pero la guía oficial del SDK pide API key. No hay que distribuirlo a terceros.
- Un orquestador que corre 24/7 con muchos agentes en paralelo agota rápido el límite de 5 horas en Pro. Max (5x) aguanta bastante más. Ultra sería el único plan sin ventana de 5 horas, pero cuesta $200.
- Para garantizar $0 adicional: no activar usage credits y asegurarse de que `ANTHROPIC_API_KEY` no esté definida en el entorno.

### Gaps
- No hay cifras absolutas oficiales de tokens, mensajes u horas por 5 horas o por semana para Pro y Max a noviembre de 2026.
- No se encontró una regla explícita sobre la cantidad de sesiones concurrentes ni sobre "uso automatizado excesivo" más allá de la frase "uso ordinario e individual".
- No se confirmó en fuente oficial que Ultra tenga 10x el uso semanal de Pro.

## 2. ChatGPT gratis: acceso programático legítimo, Codex CLI y ToS sobre automatizar la web

### Takeaway
La única vía legítima sin pagar es Codex (CLI, IDE o cloud) iniciando sesión con la cuenta de ChatGPT. Según el help center de OpenAI, Codex está incluido también en Free y Go, pero con un cupo bajo y sin cifras públicas confirmadas. La API de OpenAI no tiene tier gratis permanente. Automatizar la interfaz web de ChatGPT (scraping o bots de navegador) queda fuera de lo permitido y arriesga la suspensión de la cuenta.

### Cited Findings
- Según los resúmenes de búsqueda del help center, Codex está incluido en todos los planes de ChatGPT, incluidos Free y Go. El login con la cuenta de ChatGPT es la vía de setup del CLI. Hay otra página de ayuda, más antigua, que dice lo contrario (que Free y Go no lo incluyen), así que las fuentes se contradicen. El texto más reciente favorece la inclusión — [OpenAI Help 11369540](https://help.openai.com/en/articles/11369540-codex-usage-limits); [Codex Pricing](https://developers.openai.com/codex/pricing) (no se pudieron abrir directamente; datos vía buscador)
- Los mensajes locales del CLI y las tareas cloud comparten la misma cuota del plan, con ventana de 5 horas y posibles límites semanales. En el CLI, `/status` muestra lo que queda. La tarjeta del plan Free permite extender el uso con créditos de ChatGPT (de pago) — [Codex Pricing](https://developers.openai.com/codex/pricing) vía buscador
- GPT-5.5 se retiró de ChatGPT y Codex el 14-oct-2026, así que la línea de modelos cambió hace poco — [Codex Pricing](https://developers.openai.com/codex/pricing) vía buscador
- Los Terms of Use vigentes permiten a OpenAI suspender o terminar el acceso, o borrar la cuenta, si determina que se violaron los Términos o las Usage Policies — [OpenAI Terms of Use](https://openai.com/policies/terms-of-use/)
- Versiones anteriores de los términos prohibían "except as permitted through the API, use any automated or programmatic method to extract data or output from the Services, including scraping, web harvesting, or web data extraction". No se pudo confirmar la redacción exacta en la versión vigente — [copia archivada de los ToS](https://www.scribd.com/document/678129345/Terms-of-use-ChatGPT); ver [OpenAI ROW Terms](https://openai.com/policies/row-terms-of-use/) (aplica a usuarios fuera de EE.UU./EEE, como Chile)
- En el foro de la comunidad, usuarios advierten que la automatización de input (AutoHotkey o bots) puede gatillar sistemas anti-bot del CDN. Es una opinión de usuarios, no una declaración de OpenAI — [OpenAI Community](https://community.openai.com/t/is-it-against-tos-to-create-autohotkey-script-to-automatize-chatgpts-input/574281)

### Inferences
- Codex CLI con cuenta Free sirve como "agente revisor" ocasional, pero no como motor principal de un orquestador: la cuota es baja y no está documentada. Plus (≈US$20) daría bastante más, pero ya no sería $0.
- Las vías de scraping o automatización de chatgpt.com (Playwright/Selenium, wrappers no oficiales) son frágiles y arriesgan la cuenta. No se recomiendan.

### Gaps
- No hay cifra numérica confirmada de mensajes de Codex por 5 horas o por semana para el plan Free a noviembre de 2026. Las páginas oficiales no se pudieron abrir desde esta sesión.
- Falta confirmar si Codex en modo `codex exec` (no interactivo) tiene reglas particulares de uso automatizado.

## 3. Google Gemini: API gratis (AI Studio), Gemini CLI, términos de datos, Jules

### Takeaway
Gemini CLI con cuenta personal de Google es probablemente la cuota gratuita más generosa para agentes de código: 1.000 requests/día y 60/min, según la documentación de Gemini CLI. La API gratis de AI Studio se recortó mucho en Flash (los reportes hablan de ~20 RPD en los modelos Flash nuevos), y Google ya no publica una tabla fija: hay que mirar los límites en AI Studio.

### Cited Findings
- Tabla de cuotas de Gemini CLI: login con cuenta de Google (Gemini Code Assist Individual) = 1.000 requests/día; Google AI Pro = 1.500; Google AI Ultra = 2.000; API key de Gemini en tier gratis sin pago = 250 requests/día — [Gemini CLI: Quotas and pricing](https://geminicli.com/docs/resources/quota-and-pricing) (vía buscador)
- En el lanzamiento, Google anunció 60 requests/min y 1.000 requests/día sin costo — [Google blog: Introducing Gemini CLI](https://blog.google/technology/developers/introducing-gemini-cli-open-source-ai-agent/)
- Las cuotas de Gemini CLI y del modo agente de Gemini Code Assist son combinadas. Un prompt en modo agente puede disparar varias requests al modelo — [Gemini Code Assist: Quotas](https://developers.google.com/gemini-code-assist/resources/quotas)
- Fuente secundaria: Google AI Plus no cuenta para Gemini CLI, y los planes Gemini for Workspace tampoco aplican — [InventiveHQ](https://inventivehq.com/blog/gemini-cli-free-tier-guide)
- API de Gemini (AI Studio): según la documentación, los límites por modelo y tier se consultan en AI Studio. Las cuotas diarias se reinician a medianoche hora del Pacífico y se aplican por proyecto, no por API key — [Gemini API rate limits](https://ai.google.dev/gemini-api/docs/rate-limits) (vía buscador)
- En el foro oficial de desarrolladores se reporta que Gemini 3.8 Flash tiene 20 RPD en el tier gratis, y que el tier gratis de Flash bajó de 250 RPD a 20 RPD (otro blog fecha ese recorte en diciembre de 2025). Una guía de 2026 da 5 RPM / 250.000 TPM / 20 RPD para 3.8 Flash — [Google AI Dev Forum](https://discuss.ai.google.dev/t/gemini-3-8-flash-free-tier-20-rpd-is-too-limited-for-practical-evaluation/180609); [NeuraPlus (oct-2026)](https://neuraplus-ai.github.io/blog/gemini-api-free-tier.html)

### Inferences
- Para un orquestador, Gemini CLI en modo no interactivo con login personal es un "trabajador gratis" razonable, dentro de 1.000 requests/día (que en modo agente equivalen a bastantes menos tareas). La API de AI Studio gratis solo sirve para llamadas puntuales: con 20 RPD en Flash no alcanza para un loop de agentes.

### Gaps
- Términos de uso de datos en el tier gratis: no se pudieron verificar en esta sesión (ai.google.dev bloqueado). Según conocimiento previo, no verificado para nov-2026, el tier gratuito de la Gemini API permite a Google usar prompts y respuestas para mejorar sus productos, con revisión humana posible. El tier pagado no lo hace. Gemini Code Assist para individuos también recopila datos por defecto, con opción de opt-out. Esto debe confirmarse en https://ai.google.dev/gemini-api/terms antes de enviar datos sensibles.
- No hay tabla oficial vigente de RPM/RPD por modelo (Pro vs Flash) para noviembre de 2026.
- Jules (agente asíncrono de Google): no se obtuvo información actual sobre su tier gratis (tareas/día) en esta investigación.

## 4. OpenRouter free, GitHub Models, Groq, Cerebras, Mistral

### Takeaway
OpenRouter da 50 requests/día en modelos `:free` (1.000/día si alguna vez se compraron ≥10 créditos, lo que ya no es $0) y 20 RPM. Groq y Cerebras tienen tiers gratis útiles para tareas rápidas de bajo valor, pero sus modelos y límites cambian seguido. Mistral redujo su oferta gratis. No se pudo verificar GitHub Models.

### Cited Findings
- OpenRouter: con menos de 10 créditos comprados en total, el límite es de 50 requests/día a modelos gratuitos; con 10 o más créditos comprados, 1.000/día. Hay además un límite de 20 requests/min. El contador diario se reinicia a medianoche UTC. Los modelos gratis populares pueden fallar por rate limiting del proveedor upstream en horas pico — [OpenRouter FAQ](https://openrouter.ai/docs/faq.md); [OpenRouter Limits](https://openrouter.ai/docs/api/reference/limits.md) (vía buscador)
- Fuente de terceros, no confirmada: las requests fallidas cuentan para el límite diario — [TrueFoundry](https://www.truefoundry.com/de/blog/openrouter-rate-limits-your-free-tier-depends-on-what-youve-already-paid)
- Groq: una fuente reporta 30 RPM / 14.400 req/día / 500.000 tokens/día para llama-3.1-8b-instant, sin tarjeta. Otra dice que Groq deprecó llama-3.1-8b-instant, llama-3.3-70b-versatile, llama-4-scout y qwen3-32b el 17-jun-2026. Las fuentes se contradicen sobre los modelos disponibles — [resumen de búsqueda; Wetheflywheel](https://wetheflywheel.com/en/ai-model-access/free-llm-api-tiers-2026/); [OpenRouter blog: Free LLM APIs compared](https://openrouter.ai/blog/tutorials/free-llm-apis-compared/)
- Cerebras: guías antiguas mencionan ~1M tokens/día gratis sin tarjeta; otra fuente dice que ahora exige tarjeta. Las fuentes se contradicen — [resumen de búsqueda; DEV Community](https://dev.to/build996/groq-vs-cerebras-vs-gemini-which-free-ai-api-is-actually-fastest-in-2026-25h1)
- Mistral: una fuente de septiembre de 2026 indica $10/mes en créditos de API, con entrenamiento sobre los datos activado por defecto (opt-out disponible). Guías antiguas citaban 1B tokens/mes gratis. No confirmado en la página de Mistral — [resumen de búsqueda; KDnuggets](https://kdnuggets.com/5-free-llm-api-providers-you-can-use-in-2026)

### Inferences
- Para un orquestador a $0, OpenRouter free (50/día) y Groq/Cerebras sirven como respaldo o para subtareas baratas (clasificación, resúmenes). No son confiables como motor principal porque los modelos y límites cambian sin aviso.

### Gaps
- GitHub Models: no se encontraron límites actuales (la búsqueda no devolvió datos). Según conocimiento previo, no verificado, tiene rate limits por modelo pensados para prototipado (decenas o pocos cientos de requests/día en modelos "low", menos en los "high").
- No se pudieron abrir las páginas oficiales de Groq, Cerebras ni Mistral para confirmar cifras de noviembre de 2026.

## 5. Modelos locales en GTX 1660 Super 6 GB + 32 GB RAM

### Takeaway
En 6 GB de VRAM caben completos los modelos coder de 3-4B parámetros en Q4 (≈40 tok/s estimados). Los de 7-8B corren con offload parcial a RAM (≈15-17 tok/s estimados). Los de 14B no caben en la GPU y solo correrían en CPU/RAM, muy lento. Sirven para tareas simples (autocompletar, lint, resúmenes de diff), pero no para revisión ni código agentic de calidad comparable a Claude.

### Cited Findings
- Qwen 2.5 Coder 3B en GTX 1660 Super 6 GB: necesita ~5,8 GB y da ~42 tok/s estimados en Q4_K_M, con poco margen para contexto largo — [WillItRunAI](https://willitrunai.com/can-run/qwen-2.5-coder-3b-on-gtx-1660-super-6gb)
- Qwen 2.5 Coder 7B en una GPU de 6 GB (GTX 1060): solo con offload, ~16,9 tok/s estimados, con ~10% del working set fuera de VRAM — [WillItRunAI](https://willitrunai.com/can-run/qwen-2.5-coder-7b-on-gtx-1060-6gb)
- Qwen 2.5 Coder 14B necesita ~13,3 GB y no cabe en 6 GB — [WillItRunAI](https://willitrunai.com/can-run/qwen-2.5-coder-14b-on-gtx-1660-ti-6gb)
- El sitio también lista Qwen 3 1.7B/4B como compatibles con la 1660 — [WillItRunAI Qwen 3 4B](https://willitrunai.com/de/can-run/qwen-3-4b-on-gtx-1660-ti-6gb)
- Todas estas cifras son estimaciones de un solo sitio, no benchmarks medidos con Ollama — [WillItRunAI](https://willitrunai.com/can-run/qwen-2.5-coder-3b-on-gtx-1660-super-6gb)

### Inferences
- Con 32 GB de RAM se pueden cargar modelos MoE de ~30B (por ejemplo, variantes Qwen3-Coder-30B-A3B en Q4, ≈18-20 GB) con la mayoría de las capas en RAM. Como el número de parámetros activos es bajo, es plausible obtener velocidades de un dígito a ~10-15 tok/s. Esto es una inferencia sin benchmark verificado en esta investigación.
- La GTX 1660 (Turing sin Tensor Cores) no tiene buen soporte FP16 en algunos backends. Ollama y LM Studio (llama.cpp con CUDA) funcionan bien en Windows con cuantización GGUF.
- Calidad: los modelos de 3-8B son útiles como "primer filtro" (formato, tests triviales, docstrings), pero fallan en razonamiento multi-archivo y tool-calling largo. No reemplazan a Claude ni a Gemini como revisores.

### Gaps
- No se encontraron benchmarks medidos (tok/s reales) en una GTX 1660 Super con Ollama, ni puntajes de coding (SWE-bench, Aider) de los modelos pequeños vigentes en noviembre de 2026.

## 6. GitHub Actions como runner gratis para agentes programados

### Takeaway
En repos públicos, los minutos de runners estándar son gratis e ilimitados. En repos privados, GitHub Free da 2.000 min/mes (Pro: 3.000). Sirve como runner gratis de la GitHub Action de Claude Code con OAuth de suscripción, con la salvedad de que en repos públicos el cron se desactiva tras 60 días sin actividad.

### Cited Findings
- GitHub Free: 2.000 minutos de Actions al mes para repos privados; GitHub Pro: 3.000. El uso que exceda la cuota se cobra a tarifa estándar. En repos públicos los minutos son gratis (excepto en los larger runners) — [GitHub Docs: Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions); [GitHub's plans](https://docs.github.com/en/enterprise-server@latest/get-started/learning-about-github/githubs-plans)
- Un artículo de terceros describe la cuota privada en dólares ($12 en Free), lo que contradice las cifras en minutos de la documentación oficial. Prevalece la documentación oficial — [DEV Community](https://dev.to/kalemi/is-github-actions-free-9g0)
- Los workflows programados corren solo desde la rama por defecto, y en repos públicos se desactivan tras 60 días sin actividad. Cada run de la Action de Claude consume minutos de GitHub, además del uso de la suscripción — [Claude Code Docs: GitHub Actions](https://code.claude.com/docs/en/github-actions)

### Inferences
- Para un repo privado: 2.000 min/mes alcanzan para ~66 min/día, por ejemplo un par de runs diarios de 10-20 minutos. Hay que limitar con `--max-turns` y `timeout-minutes`.
- Alternativa: las tareas programadas en la nube de Claude no consumen minutos de GitHub y corren en infraestructura de Anthropic. Con suscripción Pro o Max son la opción más simple a $0 adicional.

### Gaps
- No se verificó si GitHub cambió en 2026 el multiplicador de minutos para runners Windows/macOS en repos privados (históricamente Windows contaba x2 y macOS x10).
