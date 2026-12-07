# Como contribuir com a CiviMap

Você pode contribuir com documentação, acessibilidade, dados geográficos públicos, código, testes e avaliação das jornadas. Este guia organiza o trabalho para que as mudanças sejam compreensíveis, verificáveis e coerentes com o escopo.

## Antes de começar

Leia o [README](README.md), o [Código de Conduta](CODE_OF_CONDUCT.md), o [ADR-0001](docs/adr/0001-stack-e-arquitetura.md) e a [matriz de requisitos](docs/produto/CVM-006-rastreabilidade.md).

Consulte o [Kanban](https://github.com/users/ferreiramateusalencar/projects/7) e as [issues](https://github.com/ferreiramateusalencar/CiviMap/issues). Use o ID `CVM-XXX` para identificar o cartão e o número real da issue para vinculá-lo no GitHub; esses identificadores não precisam coincidir.

Para uma mudança pequena e bem delimitada, proponha diretamente um pull request. Antes de iniciar mudanças de arquitetura, dependências, modelo de dados, permissões ou metodologia ambiental, discuta objetivo e impacto em uma issue.

## Preparação e estado do ambiente

Esta etapa entrega a base documental. Para trabalhar nela, basta Git e um editor Markdown:

```bash
git clone https://github.com/ferreiramateusalencar/CiviMap.git
cd CiviMap
```

Quem não possui permissão de escrita deve criar um fork no GitHub e clonar a própria cópia. O pull request deve ter a CiviMap como repositório de destino.

A implementação seguirá a stack proposta no ADR: React, TypeScript, Vite, Fastify, Node.js 24 LTS e PostgreSQL/PostGIS. O gerenciador de pacotes, o lockfile, as variáveis de exemplo e os scripts de instalação e execução serão definidos com o primeiro incremento de código. Use as instruções da versão com a qual estiver trabalhando.

Ambientes locais e de teste devem usar dados sintéticos. Credenciais de demonstração, quando necessárias, devem pertencer a ambientes isolados.

## Branches e fluxo de trabalho

Adotamos as [convenções Git do mantenedor](https://github.com/ferreiramateusalencar/convencoes-git), em especial as [diretrizes de commit](https://github.com/ferreiramateusalencar/convencoes-git/blob/main/COMMIT_GUIDELINES.md) e a [política de merge](https://github.com/ferreiramateusalencar/convencoes-git/blob/main/MERGE_POLICY.md).

| Branch | Uso |
| --- | --- |
| `main` | Base estável; mudanças por pull request |
| `feature/*` | Novas funcionalidades e incrementos de documentação |
| `fix/*` | Correções delimitadas |
| `hotfix/*` | Correções urgentes, iniciadas a partir de `main` e revisadas por PR |
| `develop` | Integração intermediária, somente se adotada pela equipe |

As regras descrevem o fluxo adotado; a proteção técnica de `main` deverá ser configurada no repositório.

1. Atualize sua cópia da branch de base.
2. Crie uma branch com um objetivo claro.
3. Faça mudanças pequenas, mantendo documentação e comportamento coerentes.
4. Execute as verificações adequadas ao que mudou.
5. Abra um PR e responda à revisão.

Exemplo para atualizar a documentação de arquitetura:

```bash
git switch main
git pull --ff-only
git switch -c feature/cvm-028-documentacao
git status
```

## Mensagens de commit

Use `tipo(escopo): descrição curta`. O escopo e o emoji são opcionais; quando usar emoji, siga o mapeamento das convenções. Prefira um cabeçalho próximo de 50 caracteres, com detalhes e referências no corpo ou no rodapé.

```text
:books: docs(readme): apresentar projeto
:sparkles: feat(cadastro): criar formulário
:bug: fix(offline): evitar duplicação
:test_tube: test(api): verificar permissões
:bricks: ci: configurar verificações
```

Para registrar uma alteração documental, selecione apenas os arquivos relacionados:

```bash
git add README.md CODE_OF_CONDUCT.md CONTRIBUTING.md LICENSE
git diff --cached
git commit -m ":books: docs: organizar documentação"
git push -u origin feature/cvm-028-documentacao
```

Use o corpo ou rodapé para informar o cartão e a issue real. Reserve `Closes #N` para mudanças que de fato atendam ao critério de conclusão da issue; referências de acompanhamento podem usar `Refs #N`. Troque `N` pelo número existente. Não feche um cartão apenas porque um arquivo foi criado.

## Organização do trabalho

| Área | Onde se concentra |
| --- | --- |
| Produto e critérios | `docs/produto` |
| Decisões tecnológicas | `docs/adr` |
| Diagramas | `docs/arquitetura/diagramas` |
| Integração adicional | `docs/integracoes` |
| Implementação futura | Caminhos propostos no ADR, criados nos respectivos incrementos |

Ao revisar uma decisão, registre contexto, alternativas e consequências. Preserve IDs do backlog e a distinção entre requisito original, decisão de engenharia e expansão do produto.

## Verificações proporcionais à mudança

| Mudança | Evidências esperadas |
| --- | --- |
| Texto ou navegação | Leitura do Markdown renderizado, links e coerência com o estado do projeto |
| Interface | Tarefa verificada em tela pequena, teclado e tecnologias assistivas aplicáveis |
| API e permissões | Contratos e cenários de autorização, incluindo tentativas de acesso indevido |
| Banco espacial | Migração reproduzível e consultas verificadas com geometrias sintéticas |
| Agregação e exportação | Respostas de rede, filtros e arquivos sem exposição individual nos cenários definidos |
| Offline | Reinício, perda de conexão, reenvio idempotente, sessão expirada e conflito |
| Data Checks | Assinatura, repetição de entrega, SHA do resultado e isolamento do cadastro |

Quando existirem scripts de lint, tipagem, testes e build, execute os pertinentes e registre os resultados. Atualize ou acrescente testes para mudanças de comportamento que precisem dessa cobertura. Uma correção textual não exige executar toda a aplicação.

Não reduza critérios de aceite nem altere validadores para ocultar falhas. Identifique verificações ainda não realizadas e as limitações das evidências apresentadas.

## Dados, privacidade e segurança

- Use exemplos sintéticos em seeds, testes, imagens, issues e demonstrações públicas.
- Não versione tokens, chaves privadas, dumps de produção ou arquivos locais com segredos.
- Separe autenticação, autorização, território e finalidade nos fluxos que tratam dados pessoais.
- Mantenha regras de proteção coerentes entre mapa, tabela, indicadores, exportação e cache.
- Documente origem, licença, período, resolução e método de toda camada geográfica proposta.
- Considere que aprovação estrutural de GeoJSON não comprova precisão, autorização de divulgação ou ausência de dados pessoais.

Para possível vulnerabilidade ou exposição, envie inicialmente um resumo pelo contato privado do [Código de Conduta](CODE_OF_CONDUCT.md#como-relatar-uma-ocorrência). Combine um meio adequado antes de compartilhar evidências sensíveis. Evite abrir uma issue pública com detalhes exploráveis ou dados reais.

## Uso de ferramentas de IA

Ferramentas de IA podem apoiar o trabalho, com revisão humana de código, fontes, licenças e resultados. Quem envia a contribuição responde por seu conteúdo.

Não envie dados pessoais, segredos ou bases restritas a ferramentas externas. Informe no PR o uso de IA quando ele for relevante para avaliar autoria, método ou revisão. Não apresente uma sugestão gerada como teste executado ou evidência de campo.

## O que informar no pull request

- Problema ou tarefa atendida, com vínculo ao cartão e à issue pertinente.
- Comportamento ou documento resultante da mudança.
- Verificações executadas e seus resultados observados.
- Impactos em privacidade, acessibilidade, dados, migração ou operação, quando houver.
- Limitações, pendências e justificativa de novas dependências.

Solicite revisão antes da integração. O fluxo prevê ao menos uma aprovação e as verificações automatizadas aplicáveis quando estiverem configuradas. Prefira `Squash and merge` para um incremento coeso; preserve commits atômicos por `Rebase and merge` quando isso ajudar a revisão. Resolva conflitos na branch de trabalho.

## Autoria e licenciamento

Envie apenas conteúdo que você tem direito de compartilhar, preserve créditos e identifique licenças de materiais de terceiros. Contribuições originais de código e documentação serão incorporadas sob a [MIT](LICENSE), sem transferência de autoria. Adaptações do Código de Conduta devem preservar sua atribuição e licença próprias.

Ao participar, siga o [Código de Conduta da CiviMap](CODE_OF_CONDUCT.md).
