# Cambios para el perfil de GitHub

Revisa y ajusta antes de correr. Cada bloque es independiente.

## 1. Perfil (bio, nombre, ubicación, web)

```bash
gh api -X PATCH user \
  -f name="Diego E. Casas" \
  -f bio="Desarrollador Java/Spring Boot + React/Next.js. IA aplicada: skills y agentes para Claude." \
  -f location="Colombia" \
  -f blog="https://cursos-saas.vercel.app"
```

Redes (LinkedIn, X): agrégalas a mano en github.com/settings/profile → "Social accounts".

## 2. README de perfil

Crea el repo especial y sube `README.md` de esta carpeta:

```bash
cd "/Users/macbookprodiegoe/Desktop/Mi WEB/github-perfil"
gh repo create diegoecasas --public --description "Mi perfil" --add-readme=false
git init -b main && git add README.md && git commit -m "Perfil de GitHub"
git remote add origin https://github.com/diegoecasas/diegoecasas.git && git push -u origin main
```

Antes: cambia `TU-USUARIO` del enlace de LinkedIn.

## 3. Descripciones y topics de los repos a fijar

```bash
gh repo edit diegoecasas/cursos-saas --add-topic nextjs,tailwindcss,typescript,vercel,saas
gh repo edit diegoecasas/onecv-api-rest --add-topic spring-boot,java,rest-api,openapi,postgresql
gh repo edit diegoecasas/onecv-frontend-react --add-topic react,vite,javascript,frontend
gh repo edit diegoecasas/brand-pack-design-sync --add-topic claude,design-system,generative-ai,python,claude-code
gh repo edit diegoecasas/prompt-spec --description "Skill para Claude Code: convierte peticiones vagas en specs con tarea, guardrails y criterios de salida." --add-topic claude-code,prompt-engineering,agent-skills
gh repo edit diegoecasas/EventoAI --add-topic llm,chatbot,typescript,events
gh repo edit diegoecasas/skill-auditor-paranoia --description "Skill que audita skills, plugins y prompts de terceros antes de instalarlos." --add-topic claude-code,security,agent-skills
```

## 4. Fijar repos

No hay API para esto. En tu perfil → "Customize your pins" → marca:
cursos-saas, onecv-api-rest, onecv-frontend-react, brand-pack-design-sync, prompt-spec, EventoAI.

## 5. Limpieza (revisa uno por uno; archivar es reversible)

Forks sin cambios tuyos, candidatos a archivar o borrar:
swirl, datasharing, sketch2code, datalab-samples, RealTimeObjectDetection, Tensorflow-in-10-Minutes, advanced-value-counts, MOVID19.

```bash
gh repo archive diegoecasas/swirl --yes   # repite por repo
```

Viejos sin descripción (decide: describir o archivar): datasciencecoursera, curso-big-data, tensorflow, Loan-Insigths, Analyzing-unicorns-companies, BMAD, Videos, studio.

Renombres de typos (GitHub redirige los enlaces viejos):

```bash
gh repo rename Loan-Insights -R diegoecasas/Loan-Insigths --yes
gh repo rename Business-Sentiment-Analysis -R diegoecasas/Business-Sentiment-Analisys --yes
gh repo rename Credit-Card-Approval-Prediction -R diegoecasas/Predicting_-Credit_Card_Approval_ --yes
gh repo rename Android-AppMarket-Analysis -R diegoecasas/Android-AppMArket-Analysis --yes
```

Mis_Inversiones_PLTW es público: si tiene datos de tu portafolio, hazlo privado:

```bash
gh repo edit diegoecasas/Mis_Inversiones_PLTW --visibility private --accept-visibility-change-consequences
```
