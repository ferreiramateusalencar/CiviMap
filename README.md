<h1 align="center">CiviMap</h1>

<p align="center">
  <strong>Inteligência territorial para cidades mais inclusivas, verdes e resilientes.</strong>
</p>

<p align="center">
  Cadastro acessível, informação geográfica e planejamento urbano orientado pelas necessidades das pessoas.
</p>

<p align="center">
  <img alt="Status: planejamento e documentação" src="https://img.shields.io/badge/status-planejamento%20e%20documenta%C3%A7%C3%A3o-7D382A"/>
  <img alt="Stack proposta: TypeScript" src="https://img.shields.io/badge/stack%20proposta-TypeScript-2C4531"/>
  <a href="LICENSE"><img alt="Licença do software: MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C4531"/></a>
</p>

<p align="center">
  <a href="https://github.com/users/ferreiramateusalencar/projects/7">Kanban</a> ·
  <a href="https://github.com/ferreiramateusalencar/CiviMap/issues">Backlog</a> ·
  <a href="docs/adr/0001-stack-e-arquitetura.md">Arquitetura</a> ·
  <a href="CONTRIBUTING.md">Como contribuir</a> ·
  <a href="CODE_OF_CONDUCT.md">Código de Conduta</a>
</p>

---

## 📌 Sobre o projeto

A **CiviMap** é uma proposta de plataforma de inteligência territorial que conecta necessidades da população e planejamento das cidades. Seu primeiro módulo organiza o cadastro voluntário de pessoas com deficiência e transforma registros autorizados em mapas e indicadores agregados.

A proposta nasceu do Projeto 13 — **Cidade Acessível: Mapeamento Socioterritorial e Demográfico**, no contexto da disciplina Projeto e Implementação de Sistemas para Web III, do curso de Análise e Desenvolvimento de Sistemas da UNIVASF.

O objetivo é apoiar decisões sobre acessibilidade, assistência social e preparação para situações de risco, com participação dos públicos envolvidos e proteção dos dados pessoais. O território inicialmente proposto é Petrolina, Pernambuco; o recorte do piloto e os interlocutores institucionais ainda serão pactuados.

## 🚧 Estado atual

**Referência: 06/12/2026.** Esta etapa reúne a definição do produto e a proposta de arquitetura. A aplicação executável, os testes funcionais, a implantação e a validação em campo são entregas posteriores.

| Frente | Situação |
| --- | --- |
| Problema, personas, escopo e indicadores | Documentos elaborados para revisão |
| Território e participação | Plano proposto; interlocutores e condições do piloto pendentes |
| Matriz de requisitos | Rastreabilidade e critérios de aceite documentados |
| Arquitetura e stack | ADR preparado; provas técnicas a executar |
| MVP e integração Data Checks | Implementação planejada |

As funcionalidades descritas abaixo representam o escopo pretendido. A existência da documentação não comprova implementação, desempenho ou conformidade.

## 🎯 Para quem estamos construindo

| Público | Necessidade atendida |
| --- | --- |
| Pessoas com deficiência e seus responsáveis, quando aplicável | Registrar e atualizar necessidades, compreender o uso dos dados e exercer seus direitos |
| Profissionais de campo | Realizar atendimento assistido em áreas com conectividade limitada |
| Planejamento urbano e assistência social | Consultar distribuição territorial de necessidades com dados agregados |
| Defesa Civil | Consultar necessidades em áreas de risco por acesso operacional restrito |
| Responsáveis pela proteção de dados | Acompanhar finalidade, permissões, solicitações e auditoria |

## 🧩 Funcionalidades previstas para o MVP

- **Cadastro voluntário e atualização:** formulário acessível, dados mínimos e informação clara sobre a participação.
- **Localização confirmada:** endereço ou posição revisados pelo usuário, inclusive em cenários rurais e sem GPS.
- **Mapas e indicadores agregados:** filtros territoriais e sociodemográficos, com avaliação do risco de identificação.
- **Consulta acessível:** tabela equivalente ao mapa e fluxos avaliados por teclado e leitor de tela.
- **Exportação consolidada:** aplicação das mesmas regras de proteção usadas nas consultas.
- **Atendimento offline:** fila local cifrada, sincronização idempotente e tratamento explícito de conflitos.
- **Análise operacional de risco:** cruzamento territorial com perfil, finalidade e acesso verificados.
- **Direitos e auditoria:** acompanhamento de solicitações e registro das operações autorizadas.

O cadastro voluntário não equivale a um censo. Suas contagens não permitem estimar automaticamente a prevalência de deficiência na população. As informações apoiam decisões humanas; não substituem avaliação institucional nem sistemas de resposta a emergências.

## 🌳 Evoluções do produto

| Recurso | Proposta |
| --- | --- |
| **CiviMap Climate** | Visualizar calor urbano a partir de variáveis térmicas, com unidade, fonte, período e resolução conhecidos |
| **CiviMap Green** | Organizar dados de arborização e cobertura vegetal e explorar sua relação com o território |
| **CiviMap Data Checks** | Validar estrutura e metadados de arquivos geográficos públicos em pull requests e devolver resultados no GitHub |

O mapa de densidade de cadastros e o mapa de temperatura representam fenômenos diferentes. As camadas ambientais dependerão de fontes e métodos próprios.

O Data Checks é uma integração adicional proposta como GitHub App, com serviço e credenciais separados do cadastro de cidadãos. Sua implementação não bloqueia as jornadas centrais do MVP. Veja a [especificação inicial](docs/integracoes/data-checks.md).

## 🛠️ Stack proposta

| Camada | Tecnologia de referência | Finalidade |
| --- | --- | --- |
| Interface | React, TypeScript e Vite | Formulários, painéis e aplicação web progressiva |
| API | Fastify 5 e Node.js 24 LTS | Regras de negócio, autorização e contratos HTTP |
| Persistência espacial | PostgreSQL e PostGIS no Supabase | Registros, territórios e consultas geográficas |
| Identidade | Supabase Auth | Autenticação, com autorização validada na API |
| Mapas | MapLibre GL JS | Visualização de camadas geográficas |
| Offline | Service worker, IndexedDB e Web Crypto | Recursos estáticos e fila local protegida |
| Integração adicional | GitHub App, Octokit e Checks API | Validação de arquivos públicos em pull requests |
| Entrega | GitHub Actions, Vercel e Railway | Verificações e implantação planejadas |

Versões exatas, dependências e scripts serão fixados na primeira implementação reproduzível. A escolha do renderizador de mapas não inclui automaticamente um serviço de mapas-base ou de geocodificação.

## 🏗️ Arquitetura de referência

O núcleo foi proposto como **monólito modular**, com uma API para cadastro, identidade, território, agregação, risco, privacidade e auditoria. O desenho separa dados pessoais, geometria precisa, agregados e metadados de integração por schemas e permissões.

![Containers planejados: interface web, API de negócio, banco espacial e serviço Data Checks, com dependências externas de identidade, mapas e GitHub.](docs/arquitetura/diagramas/02-containers.svg)

Na infraestrutura de referência, a Vercel entrega a interface estática, a Railway executa a API persistente e o Supabase mantém identidade e banco. O Data Checks terá implantação isolada quando for implementado. Região, orçamento, recuperação e limites dos serviços serão definidos antes do piloto.

Consulte o [ADR-0001](docs/adr/0001-stack-e-arquitetura.md) para justificativas, alternativas, diagramas C4, riscos e critérios das provas técnicas.

## 🔒 Privacidade e acessibilidade

A demonstração acadêmica utilizará **dados sintéticos**. O uso de dados reais depende da definição institucional de finalidade, responsabilidades, bases aplicáveis, transparência, controle de acesso e operação.

O desenho prevê que consultas gerenciais recebam agregados calculados no servidor. Endereços e posições individuais ficam restritos aos fluxos autorizados. Exportações, filtros e tabelas devem seguir a mesma política de divulgação.

A cifra da fila offline exige uma prova específica de chave, desbloqueio, recuperação e expiração. Acessibilidade será avaliada nas jornadas essenciais, tendo o WCAG 2.2 como referência. Essas verificações integram o desenvolvimento; ainda não constituem resultados de conformidade.

## 📚 Documentação

| Documento | Conteúdo |
| --- | --- |
| [CVM-001](docs/produto/CVM-001-brd-escopo.md) | Problema, propósito e proposta de valor |
| [CVM-002](docs/produto/CVM-002-personas-jornadas.md) | Personas e jornadas prioritárias |
| [CVM-003](docs/produto/CVM-003-escopo-roadmap.md) | Escopo, prioridades e marcos |
| [CVM-004](docs/produto/CVM-004-indicadores.md) | Indicadores e limites de interpretação |
| [CVM-005](docs/produto/CVM-005-territorio-participacao.md) | Território e plano de participação |
| [CVM-006](docs/produto/CVM-006-rastreabilidade.md) | Matriz de requisitos e critérios de aceite |
| [Matriz em CSV](docs/produto/CVM-006-rastreabilidade.csv) | Versão editável da rastreabilidade |
| [ADR-0001 — CVM-028](docs/adr/0001-stack-e-arquitetura.md) | Stack, decisões e arquitetura |
| [Data Checks](docs/integracoes/data-checks.md) | Especificação da integração adicional |

## ▶️ Como começar

Para consultar a documentação localmente, clone o repositório:

```bash
git clone https://github.com/ferreiramateusalencar/CiviMap.git
cd CiviMap
```

Abra este arquivo em um visualizador Markdown e siga os links da documentação. Nesta etapa, não há um procedimento de instalação da aplicação; os comandos de execução serão publicados com os manifestos, o lockfile e a primeira versão de código.

Para colaborar agora, selecione um cartão no [backlog](https://github.com/ferreiramateusalencar/CiviMap/issues), leia o [guia de contribuição](CONTRIBUTING.md) e proponha uma alteração delimitada.

## 🗺️ Organização prevista do código

| Caminho proposto | Responsabilidade |
| --- | --- |
| `apps/web` | Interface e experiência offline |
| `apps/api` | API de negócio e módulos do domínio |
| `apps/data-checks` | Serviço isolado da integração GitHub |
| `packages/contracts` | Contratos compartilhados |
| `packages/geodata-validation` | Validação de arquivos geográficos públicos |
| `supabase/migrations` | Evolução versionada do banco |
| `tests` | Cenários de verificação |
| `docs` | Produto, decisões e arquitetura |

Os diretórios de implementação serão criados nos respectivos incrementos. A tabela descreve a organização proposta no ADR.

## 🎨 Identidade visual

| Cor | Código | Uso proposto |
| --- | --- | --- |
| Verde floresta | `#2C4531` | Marca e elementos principais |
| Argila | `#7D382A` | Destaques e ações pontuais |
| Oliva claro | `#BAB99E` | Apoio visual e superfícies secundárias |
| Areia | `#F6EBDE` | Fundos e respiro |
| Carvão | `#151313` | Textos e contraste |

A seleção dos pares de cores depende de verificação de contraste. Nas camadas analíticas, as escalas terão significado e legenda próprios, sem depender exclusivamente de cor para transmitir informação.

## 🤝 Contribuição e comunidade

São bem-vindas contribuições em documentação, acessibilidade, mapas, desenvolvimento, testes e avaliação de uso. Seguimos as [convenções Git de Mateus Alencar Ferreira](https://github.com/ferreiramateusalencar/convencoes-git), com commits semânticos e revisão por pull request.

Leia [CONTRIBUTING.md](CONTRIBUTING.md) e [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Relatos públicos devem usar exemplos sintéticos. Para assuntos de conduta ou possível exposição de dados, utilize o contato privado indicado no Código de Conduta.

## 📄 Licenciamento

O código e a documentação original da CiviMap são disponibilizados sob a [licença MIT](LICENSE). O [Código de Conduta](CODE_OF_CONDUCT.md) possui atribuição e licença específicas ao final do documento.

Dependências, bases geográficas e outros materiais de terceiros mantêm seus próprios termos. A licença do software não autoriza a publicação de cadastros pessoais, não transfere direitos de terceiros e não implica endosso institucional.

## 👨‍💻 Autoria e manutenção

**Mateus Alencar Ferreira** — [@ferreiramateusalencar](https://github.com/ferreiramateusalencar)

- GitHub: [CiviMap](https://github.com/ferreiramateusalencar/CiviMap)
- LinkedIn: [Mateus Alencar Ferreira](https://www.linkedin.com/in/mateus-alencar-ferreira/)

<p align="center">
  <strong>Conhecer o território para planejar cidades que incluam mais pessoas.</strong>
</p>
