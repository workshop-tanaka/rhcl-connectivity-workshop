# rhcl-connectivity-workshop

Workshop **Red Hat Connectivity Link — a API como plataforma**, empacotado
para o [RHDP Field Sourced Content](https://github.com/rhpds/field-sourced-content-template)
(item *Field Sourced Content - OpenShift Base*).

O motor é o repositório [rhcl-connectivity-demo](https://github.com/workshop-tanaka/rhcl-connectivity-demo):
`provision.sh` monta a plataforma, `demo.sh` conduz cada ato. Este repositório
só o **embala**: um Job que o clona numa tag e o executa, o Showroom com o
roteiro, e o `userinfo` que o RHDP mostra na página do pedido.

```
rhcl-connectivity-workshop/
├── Chart.yaml, values.yaml      chart Helm (padrao Ansible do template)
├── templates/                   Namespace, SA + cluster-admin, ConfigMap, Job
├── playbooks/site.yml           o Job: clone -> new-env -> provision -> preflight -> showroom -> userinfo
├── playbooks/roles/deploy-showroom   copiado do template do RHPDS
├── site.yml, ui-config.yml      Antora + UI do Showroom
├── content/                     o roteiro, um modulo por ato
└── catalog/                     stub para o catalogo comunitario do RHPDS
```

## Como pedir no RHDP

> **Desde 2026-11-27 o workshop é um cluster por participante** (instância
> única, `workshop.modo: unica`): o participante é admin do cluster e o
> ambiente é a demo completa, com Service Mesh, Developer Hub, GitLab, Argo CD,
> Tekton e Service Interconnect. O modo de turma (N participantes no mesmo
> cluster) ficou congelado na edição `v1.2` / onda `workshop-v0.141`. O passo a
> passo de uma entrega está em
> [docs/IMPLANTACAO.md](https://github.com/workshop-tanaka/rhcl-connectivity-demo/blob/main/docs/IMPLANTACAO.md),
> no repositório da demo. O que segue aqui é só o pedido.

Item **Field Sourced Content (Dedicated Clusters)**, um pedido por participante
(ou um pedido com N clusters), com:

| parâmetro | valor |
| --- | --- |
| `host_ocp4_installer_version` | `4.22` (em uso: 4.22.22, 2026-11-28) |
| `cluster_size` | `multinode`, 3 workers de 16 vCPU / 32 Gi (o padrão); um pedido `compact` está por medir |
| *Create users* | **1** — mais de um é recusado no render do chart |
| `existing_gitops` | `true` no Dedicated (o GitOps já vem) |
| repositório | `https://github.com/workshop-tanaka/rhcl-connectivity-workshop.git`, **a tag da onda** (não `main`), path `.` |

Antes do pedido, a Release da tag com os pacotes de plugin do portal precisa
existir: `bash scripts/plugins-release.sh publica <tag>` na demo, de um cluster
aprovado. Dois atributos do `values.yaml` escolhem camadas: `workshop.cadeia`
(SonarQube, Nexus, ACS; `"0"` por padrão) e `workshop.interconnect` (o Módulo
4; `"1"` por padrão). Com os clusters no ar, `bash scripts/frota.sh entra` na
demo faz o login em todos a partir dos YAML do pedido.

[IMPORTANT]
O campo de revisão do pedido é a **quarta** ref da onda, e a única que não está
num arquivo deste repositório — ninguém a valida por você, e o CI não a alcança.
Digitar `main` ali anula o resto do congelamento: o ambiente passa a montar o
chart do branch, e dois pedidos em dias diferentes deixam de ser o mesmo
workshop. Veja a seção de promoção abaixo para a tag corrente.


Não há ELB nem DNS público nesse item: o Gateway é publicado por Route
passthrough com o certificado do próprio cluster. Por isso o ato de
TLSPolicy/DNSPolicy (3b) **não** entra neste workshop.

## O que o Job faz (~40 min na instância única)

1. pré-flight de RBAC; baixa `oc` (do próprio cluster), `helm` e `yq`;
2. clona `rhcl-connectivity-demo` na tag de `values.yaml` (`demo.ref`);
3. `new-env.sh` gera a camada de hostname a partir do domínio que o RHDP injeta;
4. `provision.sh operators mesh platform gateway devportal demo consoles tracing dashboards gitlab`;
5. `preflight.sh core` — o Job **falha** se o caminho de dados não responde;
6. **instância única:** `gitlab-seed.sh`, `gitops` e `identity`, o portal
   (`rhdh/install.sh`, `setup-gitlab.sh`), os plugins baixados da Release da
   tag (`plugins-release.sh baixa` + `registry-publish.sh`), `cicd` (e
   `security` com `workshop.cadeia`), `credenciais`, `samples`,
   `interconnect` (com `workshop.interconnect`), `gitops` e `identity` de novo,
   `setup-plugins.sh` e `setup-catalog.sh`, e o **`preflight.sh` completo**
   como portão;
7. adota o Showroom que o RHDP publicou: mescla hosts, chaves de teste, URLs e
   o admin do cluster no `user_data` dele, reinicia o pod, clona a demo no
   terminal e o abre dentro do repositório; `preflight.sh showroom` fecha;
8. escreve o ConfigMap `userinfo`.

A camada de demo (`base/`) **não** é um Application do Argo de propósito: quatro
passos editam objetos ao vivo (canário, fault injection, Limitador a zero,
PERMISSIVE) e `selfHeal` os reverteria em segundos.

## Promover uma versão nova: as quatro refs de uma onda

Desde a `workshop-v0.18` **nada aqui flutua**. Promover é mover as quatro para
a tag nova, e o CI falha se uma delas divergir ou voltar para um branch:

| ref | arquivo |
| --- | --- |
| `demo.ref` | `values.yaml` — o repositório da demo (o motor) |
| `ansible.repository.branch` | `values.yaml` — o playbook |
| `showroom.content.repoRef` | `values.yaml` — o conteúdo Antora |
| `revision` | `catalog/rhcl-connectivity-workshop.yaml` — o chart |

Antes era só `demo.ref`, e as outras três em `main`. A consequência aparecia
longe: o ambiente pedido na segunda e o pedido na quarta **não eram o mesmo
workshop**, e uma correção no meio da semana fazia os antigos divergirem sem
explicação. É a lacuna G1 do `docs/FROTA.md` no repositório da demo.

O preço disso: corrigir conteúdo deixou de ser push no `main`. Uma correção de
página precisa de tag nova (ou mover a tag) e de recriar o pod do Showroom.

## `rollout restart` NÃO atualiza os atributos

Editar o conteúdo e rodar `oc rollout restart deploy/showroom` republica o
**texto**, porque o Showroom clona o repositório de novo. Mas os valores que o
conteúdo cita — hosts, chaves, URLs do GitLab e do Dev Spaces — vêm do
ConfigMap `user_data`, que **só o playbook escreve**.

Consequência medida duas vezes em 2026-09-18/19: a página publicada mostra o
texto novo com os **placeholders** (`cluster-guid.dominio.exemplo`), e os links
não abrem. Nada avisa.

| mudou o quê | o que basta |
| --- | --- |
| só o texto de uma página | `rollout restart` |
| qualquer atributo novo, ou um valor do cluster | **sync do Job** |

```bash
argocd app sync rhcl-workshop     # ou o patch em .operation do README abaixo
```

## Se o Job falhar: corrigir e fazer push não basta

O Job é um *hook* de Sync do Argo, e hook não entra na comparação de estado:
depois de uma falha a Application aparece `Synced/Healthy` e o auto-sync
**não** reexecuta nada, mesmo com commit novo (medido em 2026-09-18, três
vezes). Depois do push, dispare o sync à mão:

```bash
argocd app sync rhcl-workshop            # ou, sem o CLI:
oc patch application rhcl-workshop -n openshift-gitops --type merge \
  -p '{"operation":{"sync":{"revision":"main","prune":true}}}'
```

Como o `provision.sh` é idempotente, a reexecução leva ~3 min.

## Medido no primeiro deploy (cluster-nsvz5, OCP 4.22.13, 2026-09-18)

| etapa | tempo |
| --- | --- |
| operators → dashboards, do zero | 6 min |
| reexecução (idempotente) | 2 min |
| Showroom (clone + Antora + pull das imagens) | 2 min |
| Job inteiro, do zero | ~12 min |

Veredito do `demo.sh check` **de dentro do terminal do Showroom**, no fim da
fase 0: `[OK]` com 3 avisos, todos da mesma família — RHDH e GitLab não
instalados (fora de propósito) e *OpenAPI não sincronizado*, porque o
APIProduct da camada de release aponta o spec para o catalog-server do RHDH,
que não existe aqui. Efeito: a aba *Definition* do API Catalog no console diz
"not yet synced"; nenhum ato depende dela. Apontar o spec para outro lugar é
assunto da fase 2, junto com o ato 6.

Dentro do terminal do Showroom: `oc whoami` é a SA `showroom` com cluster-admin,
`oc whoami -t` devolve token, e `git`, `python3` e `curl` existem — tudo que o
`demo.sh` precisa. `~` aponta para `/data` (não gravável); o volume persistente
é `/home/lab-user`.

**SCC fixada de propósito.** Com cluster-admin a SA do pod passa a poder usar a
SCC `anyuid`, que vence a `restricted-v2` por prioridade: o pod nasce (ou
renasce num restart) como uid 1000 e o volume, montado `root:755` sem
`fsGroup`, deixa de ser gravável — e os arquivos que o participante já tinha
ficam de outro dono. O playbook anota o Deployment com
`openshift.io/required-scc: restricted-v2`, então o uid é sempre o mesmo e o
`fsGroup` torna `/home/lab-user` gravável. Medido nas duas ordens no nsvz5.

## Testar localmente

```bash
bash scripts/valida-conteudo.sh          # o que o CI roda: render + links + nav
helm lint . && helm template t . --set deployer.domain=apps.exemplo.com | head -50
ansible-playbook --syntax-check -i localhost, playbooks/site.yml
```

O `valida-conteudo.sh` mede o **HTML renderizado**, não o fonte, e é por um
motivo: em 2026-10-02 um endereço da API abria dentro do painel do Showroom e
derrubava o workshop, com o `^` (`target=_blank`) presente em 100% dos macros
de link — o defeito estava numa URL **auto-linkada**, fora de macro, que
nenhuma leitura do `.adoc` pegaria. Ele precisa do `asciidoctor`
(`gem install --user-install --no-document asciidoctor`).

O conteúdo Antora renderiza com o [showroom-content](https://github.com/rhpds/showroom-content)
ou qualquer Antora 3 (`npx antora site.yml`).

## O que o participante lê, e o que fica com quem escreve

"Medido" e "não medido" são a disciplina de quem escreve o guia, não
informação para quem o lê (decisão de 2026-10-28). No texto das páginas:

- fica o **fato**, sem o selo: "nesta versão o `x509` não enxerga o
  certificado", e não "medido neste ambiente: ...". O número fica quando ele é
  o conteúdo;
- o que o guia **não confirmou** ou sai, ou vira "a conferir no seu ambiente",
  curto e num bloco oculto, nunca no corpo do passo;
- a contabilidade do método vive nas mensagens de commit, nos documentos de
  engenharia da demo e em `edicoes/ROADMAP.md` (o que cada edição ainda vai
  medir).

O `valida-conteudo.sh` reprova "medido/não medido" nas páginas; as exceções
de outro sentido (o *medidor* do Grafana, "medir por parceiro") ficam em
`scripts/valida-conteudo.permitidos`, um trecho por linha.
