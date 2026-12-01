# Aprovação — onda do cluster dedicado (2026-11-28)

## Resumo executivo

Em um dia, com três clusters Dedicated do pedido 8zq2q como bancada:

1. **O Job do RHDP passou a provisionar o ambiente inteiro sem ninguém
   olhar**: três causas de falha achadas e consertadas (yq ausente, Showroom
   duplicado, Argo com 2 Gi), mais a esteira da Fase 5, antes só da turma.
   Falta a prova final com a tag pushada: `workshop-v0.144`, pronta nos dois
   repositórios.
2. **O guia virou um workshop de um participante admin de um cluster
   completo**: sem turma, userN, perfis ou instrutor; cinco módulos práticos
   (Service Mesh, Service Interconnect e Developer Hub deixaram de ser
   "em breve"); uma organização só, por módulos; o participante faz, prevê,
   observa e desfaz, e o `demo.sh` virou atalho declarado.
3. **Tudo o que afirma saída foi executado no 27zfm**, inclusive o Módulo 5
   pelo navegador, o que expôs e corrigiu três defeitos dos templates da
   demo (o canário da borda não funcionava) e um do portal (login do GitLab).
4. **Desperdício cortado onde não havia uso**: SonarQube, Nexus e ACS viram
   opcionais; o Service Interconnect entra barato; o pedido compact fica
   para medir.

Prévia local do guia: `http://127.0.0.1:8765/modules/index.html` (build do
Antora a partir de `main`; os atributos de hostname aparecem como placeholder).

### O que fazer depois das 18h, em ordem

1. Ler este arquivo e marcar `[x]`/`[-]`; o que for `[-]` eu reverto.
2. Autorizar o push: `main` + `workshop-v0.144` nos dois repositórios, a
   Release dos plugins da tag (do registry do dcrth, já com o plugin 0.16.1),
   e o sync do 27zfm para a tag. O Job leva ~40 min; o portão é o
   `preflight.sh` completo mais o do Showroom.
3. Com o 27zfm verde, apontar 2gc5b e pd5gg para a mesma tag (um deles com
   `workshop.cadeia=1`, para medir a diferença) e fazer o pedido compact.
4. Destruir os três no fim do dia do teste.

---

Um item por linha: `[ ]` aguarda decisão, `[x]` aprovado, `[-]` omitido. Cada
item diz **o que** mudou, **onde**, e **por quê** (a justificativa é o que
você aprova ou recusa; o texto você pode mandar reescrever depois).

Convenção dos repositórios: *demo* = `rhcl-connectivity-demo`, *workshop* =
`rhcl-connectivity-workshop`. Tudo o que está aqui foi commitado em `main`
dos dois; o que ainda não foi pushado está marcado.

---

## 1. Plataforma e provisionamento (feito e medido no pedido 8zq2q)

- [ ] **1.1 `frota.sh entra`** (demo, `scripts/frota.sh`). Lê os YAML do
  ResourceClaim que o RHDP entrega, um por cluster, em `frota/pedidos/` (a
  estrutura `<pedido>/<guid>/<guid>.yaml` que você criou é a esperada; a busca
  é recursiva e o YAML do pedido é ignorado com aviso). Faz o login como o
  `admin` do ocp-field-asset (não é o kubeadmin), grava `frota/kc-<guid>` e a
  linha no `frota.local` com a URL do Showroom. **Por quê:** três clusters por
  onda tornam o login manual a parte mais lenta e mais sujeita a kubeconfig
  trocado.
- [ ] **1.2 CA do cluster pinada, sem `insecure`** (demo, `frota.sh entra`).
  A API dos Dedicated é assinada pela CA interna `kube-apiserver-lb-signer`;
  em vez de desligar a verificação de TLS (como todos os kubeconfigs antigos
  de `frota/` faziam), a cadeia servida é gravada em `frota/ca-<guid>.crt` no
  primeiro contato e pinada no login. `INSECURE=1` é opt-in explícito.
- [ ] **1.3 yq no bootstrap do Job** (workshop, `templates/job.yaml`). Causa
  da falha dos três clusters da v0.142: `setup-plugins.sh` e
  `setup-catalog.sh` exigem o yq v4 e a imagem ubi9/python-311 não o tem.
  Baixado com versão e sha256 pinados, ao lado do oc e do helm.
- [ ] **1.4 O Job adota o Showroom do RHDP** (workshop, `playbooks/site.yml`).
  Na v0.143 o Job publicou um segundo Showroom (`showroom-rhcl`) com os
  atributos certos, enquanto o participante abre o do RHDP
  (`showroom-<guid>-1`), que ficou com placeholders e terminal vazio. Agora o
  Job descobre o namespace do RHDP, mescla os atributos na ConfigMap dele,
  reinicia o pod e faz o clone no terminal dele. **Por quê:** dois Showrooms
  é desperdício e o visível era o errado.
- [ ] **1.5 `workshop.cadeia`** (workshop, values/job/site; demo,
  `provision.sh cicd` com `SEM_CADEIA=1`). SonarQube, Nexus e ACS viram
  opcionais, desligados por padrão no modo única; o Tekton fica (a pipeline
  `valida-policies` é a esteira do guia). **Por quê:** nenhuma página do guia
  os abre, só o ACS reserva 18 Gi e 8 cores, e a cadeia custa ~15 min de Job.
  Volta a ligado por padrão quando o Módulo 5 prático usar o template 5.
- [ ] **1.6 `workshop.interconnect`** (workshop). O Service Interconnect sobe
  sozinho, sem as outras camadas pesadas, para o Módulo 4. **Padrão `1`**:
  no 27zfm a camada inteira reserva 0,25 Gi e 50 m em quatro pods mais dois
  do operador, sobe em cerca de oito minutos, e o túnel carregou tráfego real
  no primeiro `traffic.sh tiers` (`in=27` no `interconnect.sh status`).
  Ressalva conhecida: o app Argo `travel-travel-packages` tem auto-sync (sem
  selfHeal); um commit novo nesse repositório devolveria o banco para dentro.
  O `interconnect.sh status` avisa.
- [ ] **1.7 Admin do cluster na página de acessos** (workshop, `site.yml`).
  `usuario_console`/`senha_console` deixam de nascer vazios: o Job os lê do
  `user_data` que o RHDP publica. **Por quê:** no modo única o participante é
  o admin; a página de preparação já tinha o bloco de login condicionado a
  esses atributos.
- [ ] **1.8 Links do GitLab na instância única** (workshop, `site.yml`).
  `repo_no_ambiente`, `repo_policies`, `config_url` apontavam para
  `workshop/roteiro`, projeto da turma que não existe aqui; agora apontam
  para `rhcl/base/rhcl-connectivity-demo` e `rhcl/policies/rhcl-policies`,
  que o `gitlab-seed.sh` cria.
- [ ] **1.9 preflight escolhe o Showroom do RHDP** (demo, `preflight.sh
  showroom`) quando há mais de um namespace `showroom-*`.
- [ ] **1.10 Onda `workshop-v0.144`** (tag local nos dois repositórios, movida
  para o último commit do dia; **sem push**: aguarda sua autorização). Contém
  tudo deste arquivo: 15 commits na demo e 41 no workshop. O plugin 0.16.1 já
  está no registry do dcrth, de onde a Release da tag sai.

### Pendente de você

- [x] **Push** de `main` + `workshop-v0.144` nos dois repositórios, e a
  Release dos plugins da tag (`plugins-release.sh publica`): feito em
  2026-11-29 09:35, com o seu ok; 11 pacotes na Release (0.16.0 e 0.16.1 do
  plugin). O 27zfm foi apontado para a tag às 09:36 e o Job recomeçou.
- [ ] **Pedido compact** no RHDP com a tag da onda, para medir se três
  workers são dispensáveis.
- [ ] **Destruir 27zfm, 2gc5b e pd5gg** no dia do teste da onda (lifespan até
  2026-12-29).

## 2. Conteúdo revisado para o cluster dedicado

Commit `cee029f` do workshop: 56 arquivos (53 páginas, 3 partials), mais os
ajustes de nav, numeração e antora em `f6e36fe`. A regra aplicada em tudo:
**um participante, um cluster, admin de tudo.** O que era mecanismo da turma
saiu; o que era conteúdo ficou.

- [ ] **2.1 Vocabulário e nomes.** `travel-agency-{user}` → `travel-agency`;
  `api-travels-{user}.{cluster_domain}` → `{api_host}`; `area-{area}` e
  `gw-area` → `ingress-gateway` e `prod-web`; `esteira-{user}` →
  `esteira-local` e `esteira-ci`; chaves de parceiro em `kuadrant-system`.
  As 93 ocorrências de `{user}`, `{sufixo}`, `{vizinho}` e `{area}`, que
  sairiam literais na página, foram a zero.
- [ ] **2.2 Os dois perfis de terminal (Infra e Dev) saem.** Blocos
  `ifdef::perfis` apagados, `ifndef` desembrulhados, `role="execute
  perfil-*"` → `role="execute"` em todos os blocos. Uma identidade
  cluster-admin; as personas (plat-eng, app-dev, acme-trips,
  initech-voyages, globex-travel) continuam personagens do roteiro, e o
  `--as=app-dev` funciona porque você é admin.
- [ ] **2.3 Instrutor, turma e login Plataforma saem.** "Instrutor" → "o
  time Red Hat que acompanha a sua sessão"; `partials/entrar-ocp.adoc` só com
  o admin; `aviso-versoes` sem "ambiente compartilhado".
- [ ] **2.4 Ressalvas de ambiente.** "Este ambiente não tem Service Mesh /
  Developer Hub / GitLab" saem de index, fronteiras, m1-05, m1-06, m3-00,
  m3-01, m3-02, m3-08, leitura-parceiros, leitura-websocket, leitura-previas,
  extra-bookinfo e acessos. "Medido neste ambiente" vira o fato (regra do CI).
- [ ] **2.5 catalogo.adoc reescrita**: de "O vizinho pede a chave" para "O
  parceiro pede a chave": o participante pede como parceiro em *My API Keys*
  (produto Travels API, tier gold), aprova como dono em *API Key Approvals*,
  chama 14 vezes, vê o Secret do produto e revoga. Entra no menu de todas as
  sessões sem o atributo `catalogo` da turma. **A conferir num cluster:** o
  nome e a chave do Secret que a console gera para um APIKey novo (l.157).
- [ ] **2.6 Fase 5 (esteira) provisionada na instância única** (demo
  `a5f2b95`, workshop `f753f9c`). `scripts/esteira-seed.sh` e a etapa
  `provision.sh esteira` criam o projeto privado `rhcl/esteira/ambiente`
  (pasta `esteira/` com o PlanPolicy, `.tekton/confere.yaml`, main protegido,
  merge só com pipeline verde), as personas no GitLab (`app-dev` Developer com
  PAT em `golden-path-personas`; `plat-eng` Maintainer), a Application
  `esteira-local`, o namespace `esteira-ci` com a conferência do Pipelines as
  Code e os webhooks. **Testado de ponta a ponta no 27zfm:** push direto
  recusado; MR do app-dev → `confere` Succeeded em 35 s; app-dev não aceita o
  próprio MR; plat-eng aceita → aplicado em 13 s; revert por MR em 4 s; MR com
  arquivo fora de `esteira/` recusado. O Job ganhou a etapa, o clone em
  `~/ambiente` no terminal com a credencial do app-dev, e o atributo
  `repo_esteira`. **Armadilha achada no cluster dedicado:** o
  application-controller do Argo do RHDP vem com 2Gi e ficou 40 min sem Ready;
  o Job agora aplica o patch da turma (CSV fora do cache + 4Gi). As cinco
  páginas da Fase 5 foram reescritas com os nomes novos e em formato workshop
  (`45b8544`): clone em `~/ambiente`, editar o silver, push direto recusado,
  MR, aprovar como plat-eng, `espera` em 13 s, desvio e revert em 4 s,
  desafios com o 405 do Developer e o MR fora de `esteira/` recusado.
- [ ] **2.7 leitura-governanca reescrita em parte**: a seção das regras de
  admissão (VAP `rhcl-tenant-tetos`) era a camada da turma e a demo não tem
  nenhuma VAP; virou "o que uma plataforma compartilhada governa sobre cada
  time", com o `--dry-run=server` voltando sem aviso no seu cluster. Se quiser
  a prova ao vivo, a demo precisa de uma VAP opcional (§4).
- [ ] **2.8 Leituras da Fase 7 unificadas**: os ramos `foco_rhcl` que
  codificavam diferença de ambiente ("a sessão rhcl não tem Service Mesh")
  foram unificados; na instância única o Service Mesh está em qualquer
  sessão (`FOCO` deixa de ir ao `provision.sh`, commit `f6e36fe`).
- [ ] **2.9 Abertura e ambiente**: 00-preparacao com uma identidade e o
  terminal dentro do clone; acessos com GitLab (repositório da demo, policies
  e `rhcl/apis`), Developer Hub e Argo CD; trilhas sem os blocos do catálogo;
  ambiente-conferir, ambiente-recomecar, ambiente-atalhos, se-algo-nao-responder
  e 99-encerramento sem turma. Página nova `ambiente-seu-cluster.adoc`
  ("O seu cluster": o que roda, o que é opcional e como ligar, o que custa).
- [ ] **2.10 Ajustes na demo que a revisão expôs**: `uso-por-versao.sh`
  lia as chaves em `travel-agency` (agora `kuadrant-system`, `72df9f7`);
  rótulo "Destino no GitHub" dos templates → "GitLab" (`39b158f`); três docs
  diziam que o ApplicationSet descobre pelo topic, e é pelo subgrupo
  (`4087164`).
- [ ] **2.11 Pendências apontadas pela revisão, a conferir num cluster:**
  saída do `topologia.sh` em m1-03; contagem de spans em m3-08 (escrita com o
  Gateway nativo); legendas "edição 1.1" nas capturas de m3-05; figura órfã
  `2-3-console-policies.png` em m1-04 (cabe um bloco "ou pela console");
  6.3 usa NetworkPolicy enquanto `demo.sh degrada` escala o Limitador a zero
  (escolher um); `trilhas.adoc` e o partial `trilha.adoc` não são ligados
  por nada na instância única (aposentar ou ligar no Job).

## 3. Conteúdo novo

### 3.1 Módulo 2 — Service Mesh (de "em preparação" para ao vivo)

O cluster dedicado tem o Service Mesh com a aplicação inteira com sidecar, o
que a turma não tinha. As páginas já existiam e funcionavam na demo; o que
mudou foi tirar a ressalva e enriquecer o que só um admin do cluster pode
fazer. Todos os comandos foram conferidos no `scripts/demo.sh` da demo
(`ato7`, `canario`, `resiliencia`, `mesh_base`, `falha`, `pos`), nos nomes de
recurso de `base/mesh/` e nos painéis de `platform-reference/monitoring/`.

- [ ] **3.1.1 m2-00-intro** — sem "(em preparação)"; seção nova "O ambiente
  deste módulo" (admin, `demo.sh`, `oc` direto, Kiali/Grafana/traces); o aviso
  de reversão diz o certo: só 2.2 e 2.3 mudam estado.
- [ ] **3.1.2 m2-01 (leste-oeste)** — seção "Antes de começar: o grafo" (Kiali
  com cadeado de mTLS); os três movimentos descrevem o que o `ato7` faz e a
  saída esperada (403 do `travels`, 200 dos quatro vendedores); seção "A
  sonda, à mão" com o `oc run` da demo; contraste opcional em PERMISSIVE com
  volta ao STRICT por `mesh_base`; explicação do `principals` (SPIFFE) da
  AuthorizationPolicy.
- [ ] **3.1.3 m2-02 (canário)** — Kiali *Versioned app graph* como segunda
  tela; o que o passo faz (dois pesos, 12 chamadas gold por passo, revert por
  trap); `timeout: 3s` e `retries` do VirtualService como ponte para a 2.3.
- [ ] **3.1.4 m2-03 (circuit breaker)** — os cinco movimentos de
  `step_resiliencia` um a um; a linha `200` na tabela esperada; a aresta
  `cars → discounts` vermelha no Kiali; `oc get destinationrule discounts -o
  yaml` com a leitura de "revertido ou não".
- [ ] **3.1.5 m2-04 (canal)** — só o navtitle ("mesh" → "Service Mesh"); o
  resto conferido e mantido.
- [ ] **3.1.6 papel-ossm** — dois ramos: nas sessões com foco em Connectivity
  Link ou Service Interconnect continua "não pratica"; na completa aponta para
  o Módulo 2 com as quatro partes.
- [ ] **3.1.7 Decisão tomada pela frente:** não prometer "o trace que
  atravessou o canário" no Tempo, porque a aplicação não propaga o header e o
  `discounts` v2 não aparece no trace (a 3.2 já explica); a divisão por versão
  fica no Kiali e no Grafana.
- [ ] **3.1.8 nav.adoc** — ".Service Mesh — a fronteira de dentro" sem
  "(em preparação)"; index, fronteiras e m3-00/01/02 perdem as ressalvas
  "este ambiente ainda não tem Service Mesh" (feito pela frente de revisão).

### 3.2 Módulo 4 — Service Interconnect (de "em breve" para prático)

A camada sobe com `workshop.interconnect` (ligada por padrão, item 1.6) e o
módulo passa de uma página de proposta para quatro partes práticas, todas
derivadas de `platform-reference/interconnect/README.md`, dos YAML de lá, de
`scripts/interconnect.sh` e do `st_interconnect` do `provision.sh`. As
saídas que o autor não podia rodar foram conferidas no 27zfm e corrigidas.

- [ ] **3.2.1 m4-00-intro** — reescrito como módulo vivo: a ideia (a
  objeção "esse banco não vai para o Kubernetes"; governança versus
  conectividade), o diagrama do desenho (Listener em `travel-db`, Link de
  saída, Connector em `travel-db-remoto`), a tabela das partes, a nota da
  camada opcional e o aviso de que só a 4.4 muda estado.
- [ ] **3.2.2 m4-01 "O banco não vai para o Kubernetes"** (~7 min, só lê) —
  a API responde; o `mysqldb` de dentro está em `0/0`; a aplicação aponta
  para `mysqldb.travel-db:3306` por variável de ambiente; o endpoint é o
  router, não um pod; `interconnect.sh status` com a lição "Ready não é
  passando" (`in=N`).
- [ ] **3.2.3 m4-02 "Dois sites, um link de saída"** (~8 min, só lê) — os
  CRs Site, Listener, Connector e Link com callouts; o log do router remoto
  (`dir=out host=skupper-router.travel-db:55671 encrypted=TLSv1.3
  auth=EXTERNAL`, conferido); por que o link usa certificado e não o convite
  (AccessGrant depende de LoadBalancer); a console do NetworkObserver.
- [ ] **3.2.4 m4-03 "Salto a salto, o que está cifrado"** (~8 min, só lê) —
  cinco saltos (TLS da borda, mTLS do Service Mesh, texto claro até o router,
  mTLS entre os routers, texto claro até o MySQL), Kiali com *Display →
  Security*, `mapa-mtls.sh` seções 3 e 4. **Correção feita por mim:** o
  salto `hotels → mysqldb.travel-db` não aparece na seção 3 (destino sem
  sidecar é mudo para o Service Mesh); a página dizia que aparecia na lista
  de "destinos sem sidecar". O trecho agora mostra a saída real do 27zfm.
- [ ] **3.2.5 m4-04 "Quando é a resposta certa, e quando não é"** (~8 min,
  muda estado) — `interconnect.sh local` e `aponta` com a volta do banco
  para dentro e para fora, a tabela de decisão (política e plano são do
  Connectivity Link; quem fala com quem, do Service Mesh; cifra local, da
  aplicação e do banco), e os casos em que não é a resposta.
- [ ] **3.2.6 papel-rhsi** — dois ramos por sessão; "Cifrar dentro de cada
  site" entra em "O que ele não faz"; os quatro objetos com link à
  documentação.
- [ ] **3.2.7 nav.adoc e numeros.adoc** — a seção ".Service Interconnect — o
  que não mora aqui" com as quatro partes; `:p-fora: 4.1` a `:p-decisao:
  4.4` nas duas sessões. m2-04-canal deixa de dizer "Módulo 4, em breve" e
  aponta para a 4.3.
- [ ] **3.2.8 Decisões pendentes de você:** (a) a URL da documentação do
  Service Interconnect está sem versão (o docs.redhat.com recusa fetch
  automatizado; o canal instala 2.2.x): confirmar e versionar em
  papel-rhsi; (b) os nomes das telas da console do NetworkObserver não foram
  escritos para não inventar; (c) tempo da 4.4 estimado em 8 min, com dois
  pares de rollouts, a conferir no cluster do RHDP.

### 3.3 Módulo 5 — Developer Hub, o caminho pavimentado (de "em breve" para prático)

O cluster dedicado tem Developer Hub, GitLab semeado e o ApplicationSet; o
módulo passa da leitura 5.1 para quatro partes práticas que percorrem os
três templates da jornada de uma API. Tudo vem de `rhdh/templates/*/template.yaml`
e dos skeletons, do `applicationset-golden-path.template.yaml`, do
`gitlab-seed.sh` e do RUNBOOK (Ato 6). Total estimado: ~60 min.

- [ ] **3.3.1 m5-00-intro** — módulo vivo: a ideia (formulário → repositório
  → Argo → cluster), pré-requisitos, tabela com ordem e tempos, o que usa do
  ambiente, e a nota de que os templates "com cadeia" ficam fora (cadeia
  opcional).
- [ ] **3.3.2 m5-01 (leitura)** — só as ressalvas "este ambiente não tem"
  trocadas; "Onde isto vira prática" lista as partes novas.
- [ ] **3.3.3 m5-02 "A API nasce pronta"** (~20 min) — template 1 campo a
  campo com os rótulos do `template.yaml` (API `reservas`, domínio
  `{cluster_domain}`, três tiers, leitura **defensiva** com a explicação do
  fail-open), o clone do repositório gerado, o Argo até Synced, `oc wait`
  Enforced nas policies, o 401 e o `verify.sh`.
- [ ] **3.3.4 m5-03 "Assinar é um merge request"** (~15 min) — template 2
  para `globex-travel` no plano `free`; o MR e o arquivo `consumers/...`
  anotado; `oc get apikey` com a condição `Pending`/`AwaitingApproval`
  (conferida no 27zfm); `200 200 200 429 429 429`; a aprovação no console
  como passo opcional; a métrica por plano no Grafana.
- [ ] **3.3.5 m5-04 "A v2 ao lado da v1"** (~15 min) — template 3 com peso
  25; o MR com os três arquivos; pesos 75/25 no VirtualService; a proporção
  nos contadores do `istio-proxy`; o Kiali; voltar atrás é o *Revert* do MR.
- [ ] **3.3.6 m5-05 "O catálogo sabe o que existe"** (~8 min, só lê) — o
  Component, as duas entidades API, a policy curada versus a descoberta
  (rótulo `rhcl.demo/origem`), a entrada do Connectivity Link no portal e o
  deep-link; limpeza opcional na ordem certa (GitLab antes do Argo).
- [ ] **3.3.7 papel-rhdh** — dois ramos por sessão; "Onde praticar" lista as
  partes.
- [ ] **3.3.8 nav.adoc e numeros.adoc** — ".O caminho pavimentado" com as
  cinco partes; `:p-produto:` a `:p-portal:` (5.2 a 5.5 na completa, 5.6 a
  5.9 na sessão de Connectivity Link).
- [ ] **3.3.9 Decisões tomadas pela frente, a confirmar:** (a) descoberta
  pelo **subgrupo** `rhcl/apis`, não pelo topic (conferido no ApplicationSet;
  três docs da demo diziam topic e foram corrigidos); (b) nome único
  `reservas`; (c) consumidor `globex-travel` no `free`, para o 429 provar o
  plano; (d) honestidade: a chave funciona no merge, antes da aprovação no
  console, e a aprovação "fecha o registro".
- [ ] **3.3.10 Validação pelo navegador no 27zfm (`5e3b69a`).** O template 1
  foi executado de verdade até a autorização no GitLab e a página m5-02 foi
  corrigida pelo que a tela mostra: não há "Create" no menu, é o
  *Self-service*; a autorização é "Login Required → GitLab → Red Hat SSO →
  Authorize rhcl-portal"; a opção de GitOps ainda dizia "pelo topic". **O
  fluxo parou em "User not found"** depois da autorização: o provider gitlab
  do portal estava sem `signIn.resolvers`, e o RHDH 1.49 casa o usuário pela
  anotação `user-id`, que as personas não têm. Conserto na demo (`9425016`):
  `usernameMatchingUserEntityName` no `setup-gitlab.sh`, aplicado no 27zfm;
  os templates deixam de dizer "GitHub" e "topic".
- [ ] **3.3.11 Módulo 5 executado de ponta a ponta** (`6a9088a`), com o
  resolver no ar: template 1 até Application Synced, policies Enforced, 401 e
  `verify.sh`; template 2 com o MR, `Pending/AwaitingApproval`, `200 200 200
  429 429 429` e o Approve na console; template 3 com o MR, o `reservas-v2`
  e o Revert. Onze capturas novas. As páginas foram corrigidas pelo que a
  tela mostrou (Descrição sem dois-pontos, a árvore do repositório, a
  sequência do Revert, `pilot-agent` em vez de `curl` no sidecar, a limpeza
  por `manifests/`, a Tela 2 sem a entidade API `reservas`). **Três defeitos
  reais dos templates da demo, em correção agora:** (a) a Descrição vai sem
  aspas para o `catalog-info.yaml` e um dois-pontos quebra o registro no
  catálogo; (b) o template 2 diz "crie o Secret antes do merge" quando o
  Secret vai no próprio arquivo; (c) **o canário do template 3 não funciona
  na borda**: o peso 75/25 está no VirtualService, e o Gateway roteia pela
  HTTPRoute, sem pesos (200 chamadas deram 57/43). A correção é dois
  Services e `backendRefs` com `weight` na HTTPRoute.
- [ ] **3.3.12 Os três defeitos corrigidos e testados** (demo `562f4fb`,
  workshop `2499084`). O template 1 gera dois Services (`<nome>` para o
  Service Mesh, `<nome>-v1` para a borda) e a HTTPRoute aponta para o `-v1`;
  o template 3 gera o Service `-v2` e reescreve a HTTPRoute com dois
  `backendRefs` e pesos, além da DestinationRule e do VirtualService para o
  leste-oeste (parâmetro novo `appsDomain`). Testado com a API `pacotes` no
  27zfm: 300 chamadas pela borda deram 225/75; o Revert devolveu 100/0 em
  5 s; AuthPolicy e PlanPolicy seguiram valendo. A descrição com dois-pontos
  registrou no catálogo sem erro (`dump` do nunjucks em todo campo livre). O
  texto da assinatura diz o que acontece. O card *Conectividade* do plugin
  passou a casar a rota pelo Service `-vN` e pelo rótulo `app` (plugin
  0.16.1, três testes novos; build e publicação no registry do dcrth em
  curso para entrar na Release da onda). A 5.8 ensina o canário onde ele
  vale: na HTTPRoute.

## 5. Estrutura do guia: uma organização só

Diagnóstico de 25 itens (em `94c3d5d`, no relatório da revisão editorial) e a
decisão que recomendo e já comecei a aplicar:

- [ ] **5.1 Uma organização, por módulos.** O guia carregava duas: o menu
  completo por módulos e a sessão de Connectivity Link por "fases 1 a 8", com
  as mesmas páginas renumeradas, mais sete trilhas da turma. Consequências
  medidas: páginas inteiras sem entrada no menu completo (esteira, versões,
  três leituras), atributos de numeração vazios produzindo "a parte  explica",
  xrefs "Fase N" que só valem numa sessão, e texto factualmente errado para
  este cluster na sessão rhcl ("sem Service Mesh por baixo"). Na instância
  única o ambiente é um só; o guia também. **O que sai:** `foco_rhcl`,
  `foco_ossm`, `foco_rhsi`, as sete `trilha_*`, a segunda tabela de
  `numeros.adoc`, `percurso-rhcl`, `nav-fase8`.
- [ ] **5.2 O nav novo** (no relatório, pronto para colar): Comece aqui →
  Módulo 1 (com o catálogo como 1.6 e os aprofundamentos opcionais) → Módulo
  2 → Módulo 3 (tempo sobe para 3.4, auditoria fecha como opcional) → Módulo 4
  → Módulo 5 = esteira (5.1 a 5.4) + caminho pavimentado (5.5 a 5.9) → Extras
  → Planejamento → Leituras de apoio → Ambiente → Para fechar.
- [ ] **5.3 Páginas a aposentar:** `fase-3..7-resumo`, `extras-resumo`,
  `trilhas` e o partial `trilha`, `papel-rhcl`; **a fundir:** `papel-ossm` em
  m2-00 (a tabela de sobreposição), `papel-rhsi` em m4-00, `papel-rhdh` em
  m5-00, `fase-esteira` em m5-00; a seção duplicada de `m1-08` (250 linhas
  repetidas só para mudar a numeração dos passos).
- [ ] **5.4 Vocabulário:** "módulo" e "parte" em todo o guia; "fase",
  "bloco", "sessão", "percurso" saem; "estação" fica só na 3.3, onde é termo
  técnico; "trilha" sai do nome dos recortes de tempo do index.
- [ ] **5.5 Padrão de profundidade de uma parte prática** (aplicado nos
  cabeçalhos; falta o corpo em m2-01..03 e m3-01..06): cabeçalho de duas
  linhas, "antes" de uma a três linhas, abertura de até 8 linhas, "O que
  você vai ver" com a aposta, 3 a 6 passos cada um com saída e uma linha "O
  que isso diz", "O que isso prova" com uma frase-tese, "Se algo não bater",
  e opcionalmente "Desafio" (**retirado em 2026-11-30**: o que o desafio
  ensinava e os passos não cobriam virou passo; o que repetia um passo saiu.
  Quem pulava o desafio perdia o fecho da parte). Tamanho-alvo 150 a 300 linhas: `extra-contextos`
  (1153), `versoes` (857), `leitura-instalacao` (833), `m1-08` (563) e
  `m1-06` (544) são candidatas a dividir.
- [ ] **5.6 Já aplicado** (`94c3d5d`): as cinco introduções no mesmo
  esqueleto; cabeçalho padrão em 30 páginas; tese só em `historia`, `index`
  como "como usar o guia"; `fronteiras` sem os quatro avisos por sessão;
  xrefs por título em vez de "Fase N" e "página anterior".
- [ ] **5.7 A estrutura única aplicada** (`00086d6`): o nav de 5.2 está no
  ar, `numeros.adoc` com uma tabela, 15 arquivos aposentados ou fundidos
  (5.3), vocabulário "módulo e parte" em todas as páginas, m1-08 com a prova
  numa versão só, fechos duplicados viraram "Para ir além". O
  `workshop.foco` do chart deixou de ter efeito (`a6a3ae3`). As cinco páginas
  em que a versão passo a passo era a da sessão rhcl (extra-dns,
  extra-listas, extra-contextos, m1-02, m1-07) foram recuperadas
  (`2bf5235`): passos numerados com os arquivos de `passos/` e os
  subcomandos dos scripts, e o script inteiro só como atalho.
  `extra-contextos` (1030 linhas) virou duas páginas, "Uma API, vários
  contextos" e **"Um hostname, várias APIs"** (`extra-prefixos.adoc`, nova).
  `m5-01` ganhou a tabela campo → arquivo e a subseção do plano. Falta só a
  frente de capturas tirar as últimas linhas de trilha das páginas dela.

### 3.4 Módulos 2 e 3 em formato workshop (`453dc9c`; demo `7d5bd17`)

Resposta direta à sua observação "apresentação, não workshop". Oito páginas
(m2-01, m2-02, m2-03, m3-01, m3-02, m3-03, m3-06, m3-08) deixam de ser "um
comando e a saída". O participante aplica os arquivos de `passos/` da demo
(novos: `passos/leste-oeste/`, `passos/canario/`, `passos/resiliencia/`) ou
roda os comandos crus (curl, oc, a API do Tempo, o audit log, o Thanos), com
"preveja" antes do resultado, saídas reais do 27zfm, "o que isso prova",
desafio e "desfazer". O `demo.sh` fica numa nota, como atalho declarado.

- [ ] **3.4.1 m2-01** — PERMISSIVE → sonda 403; STRICT → `exit=56`; os cinco
  serviços (travels 403, vendedores 200); apagar o VirtualService e ver o
  round-robin, aplicar o 90/10 e ver 89/11. Desafio: deixar o travels falar
  com o discounts, e desfazer.
- [ ] **3.4.2 m2-02** — os quatro pesos do canário aplicados um a um
  (75/25, 50/50, 25/75, 0/100) com a divisão conferida a cada passo; desafio:
  o rollback. Antes era um comando que fazia tudo.
- [ ] **3.4.3 m2-03** — 20 chamadas sequenciais, o circuit breaker, 40
  concorrentes, o flag lido direto no sidecar. **Fato que mudou:** no 27zfm,
  em três rajadas, só aparece `UO` (overflow); o `UH` (ejeção) depende do
  destino falhar de verdade. A página e o YAML de referência dizem isso.
- [ ] **3.4.4 m3-01 e m3-02** — o contador do discounts nos dois sidecars;
  chamadas com e sem o header `user`; a API do Tempo lida pelo participante:
  Gateway 18,1 ms contra travels 7,8 ms, a diferença é a plataforma; desafio:
  o trace de um `401` tem um span só.
- [ ] **3.4.5 m3-03** — as seis estações viram comandos crus, com aposta
  antes e as saídas reais (os dois `realm` do 401, o 429 com os cabeçalhos,
  `RBAC: access denied`, a rota pega-tudo).
- [ ] **3.4.6 m3-06** — `oc patch --as=app-dev` Forbidden; o audit log lido
  com `oc adm node-logs`; managedFields antes e depois; o histórico do Argo;
  o Thanos por plano e por parceiro. Desafio: a chave vazada.
- [ ] **3.4.7 m3-08** — "preveja" nos três passos, tempos do 27zfm,
  desafio `/travels/Rome`, seção "Desfazer".
- [ ] **3.4.8 Decisões pendentes de você:** (a) o desafio da 2.3 ensina
  `pilot-agent request POST reset_counters` (zera o contador do sidecar); a
  alternativa é comparar antes/depois; (b) um desafio "desligar o próprio
  tracing" foi descartado porque `Telemetry disableSpanReporting` não
  surtiu efeito em 20 s no 27zfm, vale investigar; (c) na sessão rhcl a 3.3
  perdeu o `negado.sh N` por estação (virou comando cru).

- [ ] **5.8 Nivelamento de profundidade** (`148e575`): Módulo 1 (1.1 a 1.9),
  `versoes`, os dez extras, planejamento e leituras no mesmo padrão dos
  Módulos 2 a 5: toda saída com "O que isso diz", toda parte com "O que você
  vai ver" e a aposta, "Desafio", "Se algo não bater" e uma tese só;
  Evidência e Configuração num colapsável. Saídas atualizadas pelo 27zfm (os
  dois `realm` do 401 em 1.1, as sete chaves em 1.2, `topologia.sh` em 1.3,
  `can-i` em 1.4, Thanos por plano em 1.5). Páginas longas: `versoes` virou
  "lançar a v2" (430) e "aposentar a v1" (`versoes-aposentar.adoc`, 344);
  `extra-contextos` perde a estratégia alternativa para
  `extra-contextos-estrategia.adoc`; `leitura-instalacao` com os campos num
  apêndice. Seis páginas seguem acima de 400 linhas porque os YAML dos passos
  são o exercício (m1-06, m1-08, versoes, leitura-instalacao,
  extra-contextos, extra-prefixos).
- [ ] **5.9 Achado que corrige o guia:** um Gateway criado num projeto novo
  fica em "Waiting for controller" porque o istiod só olha namespaces com os
  rótulos dos `discoverySelectors` (`rhcl.demo/lab`, `rhcl.demo/tenant`,
  `istio-injection`); os scripts da demo rotulam, o participante à mão não.
  As quatro páginas que criam Gateway (extra-contextos, extra-dns,
  extra-prefixos, m1-08) ganharam o `oc label namespace ... rhcl.demo/lab=...`
  e um bullet em "Se algo não bater".
- [ ] **5.10 Decisões pendentes de você:** (a) 1.1 mostra agora os dois
  `realm` do 401 (chaves de parceiro e chaves do catálogo), em vez do único
  da edição anterior; (b) um desafio "chave sem plano → unclassified" foi
  descartado porque um Secret só com `app: partner` devolve 401, não 429, a
  investigar; (c) `extra-grpc` dizia "1.4.3, a versão corrente" e passou a
  dizer "1.4, a versão deste ambiente".

## 4. Recomendações que ficam para a próxima onda

Em ordem do que eu faria primeiro.

- [ ] **4.1 Validar o Módulo 5 de ponta a ponta num cluster** (template 1 →
  Argo → 401; template 2 → MR → 429; template 3 → 75/25 → revert). As saídas
  das páginas vieram dos skeletons e do RUNBOOK, não de uma execução.
- [ ] **4.2 Pedido compact**: três control planes de 16 vCPU e 64 Gi, sem
  workers, cabem os 118 Gi de reserva da demo completa. Se o preflight ficar
  verde, o pedido padrão muda e cada participante custa metade das VMs.
- [ ] **4.3 Trilhas na instância única**: hoje o Job não liga `trilhas`.
  Decidir entre aposentar as sete trilhas (e a página "Escolha a sua
  trilha") ou fazer o Job construí-las como o `tenant.sh` fazia.
- [ ] **4.4 VAP opcional** na demo para a leitura de governança voltar a ter
  a prova ao vivo (`--dry-run=server` com aviso).
- [ ] **4.5 `workshop.cadeia` volta a `1`** quando o Módulo 5 ganhar a parte
  do template 5 (API com imagem própria: SonarQube, Nexus, ACS).
- [ ] **4.6 Developer Lightspeed** depois da primeira onda limpa (decisão
  anterior).
- [ ] **4.7 TLSPolicy e DNSPolicy no `prod-web`, Limitador com Valkey,
  Extension SDK, portais de parceiro, console customizada, trilha do
  apresentador**: candidatos já listados antes, agora sem a restrição da
  turma.
- [ ] **4.8 Perguntar ao time do field asset** se há variante sem ODF: são
  27 Gi e 10 cores por cluster que a demo não usa.
- [ ] **4.9 Edição**: `vX.Y-unica` ou a própria `vX.Y`, quando a instância
  única virar o padrão de entrega.

## 6. Reorganização por produto (2026-12-01)

Pedido: quem fizer só o Módulo 1 tem de saber, sem ler a página, o que dos
Módulos 3 e 5 se aplica ao que praticou. Cada parte ou é de um produto só, ou
é mista, isolada no fim e dizendo que pede os dois módulos.

- **Toda parte numerada diz o produto** na linha logo abaixo do título
  (`**Produto:** ...`). O `valida-conteudo.sh` reprova parte sem ela.
- **Módulo 3 em três blocos:** Connectivity Link (3.1 a 3.6: onde morreu com
  cinco estações, onde gastou o tempo, queda, alerta, painéis, auditoria),
  Service Mesh (3.7 rastreável, 3.8 trace sem o passo 4) e a mista nova 3.9
  *Duas fronteiras, uma recusa* (a estação do sidecar, o mesmo `403` com dois
  donos, o trace de dentro diante do `401` da borda, sorteio entre as seis).
  O `negado.sh` passou a numerar a borda de 1 a 5 e o sidecar como 6.
- **Módulo 5:** as nove partes são Connectivity Link; a 5.8 conta a divisão
  da v2 no próprio Gateway (`destination_service_name` do `istio_requests_total`
  do `prod-web`), sem sidecar nem Kiali. A mista nova 5.10 *O que o template
  declarou por dentro* lê o `50` a `53`: o `403` de quem chama por dentro, o
  `VirtualService` que hoje não decide nada, e o Kiali.
- **Módulo 1:** a 1.7 é a base do Módulo 5 -- a introdução e o fim da 1.5 não
  oferecem mais parar antes dela. A trilha "só Connectivity Link" está na
  página inicial e na introdução do Módulo 1.

**Conferido no 2bzrz:** os comandos da 3.9 (sidecar `403`/`404`, o corpo do
`prod-web-deny-all`, um span só no trace do `401`), o `negado.sh` novo e a
contagem por destino no Gateway (com o `travels`).

**A conferir quando houver um `reservas`:** a saída do passo 5 da 5.8
(~30/10) e os três passos da 5.10 (nomes `reservas-mtls` e
`reservas-callers`, o `403` do `travels` para `reservas.reservas:8000`, os
pesos do `VirtualService`).
