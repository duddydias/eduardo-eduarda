# eduardo-eduarda

# E & M — Eduardo & Maria Eduarda

Site de casal estático hospedado no GitHub Pages (`duddydias.github.io/eduardo-eduarda`) com autenticação e sincronização em tempo real via Firebase (plano Spark).

## Stack & Arquitetura
- **Front-end:** `index.html` único (HTML + Tailwind via CDN + JS ES Modules).
- **Backend/BaaS:** Firebase Auth (e-mail/senha) + Cloud Firestore (`artifacts/eduardo-e-maria/public/data/...`).
- **Coleções no Firestore:**
  - `moments` — linha do tempo horizontal (com edição e imagem comprimida em base64).
  - `notes` — mural do carinho (com edição e imagem opcional).
  - `plans` — planos de 2027 (links ou arquivos; arquivos grandes usam chunking automático em `plans/{planId}/chunks` com `CHUNK_BASE64_LEN = 600000`).
  - `dates` — calendário de próximos dates.
  - `settings/links` — links protegidos carregados apenas após login (`playlist`, `photos`, `footerPlaylist`).

## Segurança Atual (Firebase & Google Cloud)
- **Firestore Rules:** allowlist restrita aos dois e-mails (`request.auth.token.email.lower()`) no escopo `artifacts/{appId}/public/data/{col}/{docId}` (+ subcoleção `chunks` em `plans`). **Sem** `email_verified == true` (contas criadas manualmente).
- **API Key (`Browser key`):** restrita por HTTP referrer ao domínio do GitHub Pages (`https://duddydias.github.io/*`).
- **Links privados:** ficam em `settings/links` no Firestore, nunca hardcoded no repositório público.

## Próximos Passos Planejados
- **Notificações via Discord Webhook:**
  - Prioridade: avisar no canal privado do Discord sempre que um **date** for criado no `dateForm`.
  - A URL do Webhook **não** deve ficar no `index.html`: salvar em `settings/links` (carregada após o login) e adicionar o campo no modal `linksModal` (`#linksForm`).
  - Usar `fetch` com `POST` em `{ content: text }` dentro de `try/catch` para não bloquear o `addDoc` caso falhe.
- **Melhorias no calendário (`dates`):**
  - Permitir **editar** dates já marcados (não só adicionar/remover) e adicionar campo opcional de local/observação.
  - Mostrar uma lista enxuta dos **próximos dates** em ordem cronológica (além dos dias destacados no mês).
- **Lugares para ir (lista discreta):**
  - Nova seção minimalista/recolhível (ex.: acordeão ou modal discreto) ou coleção no Firestore (`places`) para anotar restaurantes, cafés e passeios.
  - Campos sugeridos: nome, bairro/cidade, nota curta ou link do Maps, status (`quero ir` / `já fomos`).
- **Reels & ideias salvas:**
  - Coleção no Firestore (`ideas` ou junto com `places`) para colar links de Reels/vídeos com título curto, tag/categoria (ex.: `date`, `viagem`, `comida`, `foto`) e observação.
  - Validar URLs com `isSafeHttpUrl()` e renderizar como links discretos (sem embed pesado para não travar a página).
- **Sorteador de dates:** atualmente marcado como "em manutenção" (pode futuramente sortear direto da lista de lugares/ideias salvas).
