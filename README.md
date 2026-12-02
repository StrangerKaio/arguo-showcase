# Argou

**Encontre e corrija segredos vazados antes que cheguem à produção.**

Scanner defensivo de identidades não-humanas (NHI) para CI, com relatório
**SARIF**, baixo ruído e foco em ação — não em alarme.

> **Status:** beta fechado. O código-fonte é privado. Esta vitrine apresenta o
> produto, a documentação pública e o canal de contato.

## O problema

Segredos vazam em arquivos `.env`, `docker-compose.yml`, workflows, notebooks e
código antigo. Quando chegam ao Git, já podem ter sido copiados, indexados ou
usados. Ferramentas barulhentas são ignoradas; ferramentas silenciosas deixam
passar.

## A solução

O Argou varre arquivos locais, aponta credenciais expostas e **mascara o valor**
no relatório. A saída em SARIF entra no GitHub Code Scanning; o código de saída
falha o pipeline apenas quando você decide.

```text
$ arguo .
Argou - relatorio de varredura
Raiz: .
Arquivos analisados: 42 | ignorados: 7 | tempo: 0.08s

[CRITICO] AWS Access Key ID
  arquivo: config/app.env:3
  valor:   AKIA**************LE (20)
  acao:    rotacione a chave e remova do historico do Git
```

## Demonstração

![Demonstração do Argou](assets/demo-placeholder.svg)

> O GIF/vídeo real será publicado aqui. Enquanto isso, a imagem acima é um
> placeholder — sem dados de clientes e sem segredos.

## Recursos

| Recurso | Community | Pro | Enterprise |
| --- | :---: | :---: | :---: |
| Varredura local de arquivos | ✅ | ✅ | ✅ |
| 18 regras de credenciais conhecidas | ✅ | ✅ | ✅ |
| Relatórios texto, JSON e SARIF | ✅ | ✅ | ✅ |
| Supressão inline e configuração TOML | ✅ | ✅ | ✅ |
| Baseline de achados | ❌ | ✅ | ✅ |
| Histórico Git | ❌ | ✅ | ✅ |
| Políticas por time/repositório | ❌ | ✅ | ✅ |
| Dashboard e relatório executivo | ❌ | ✅ | ✅ |
| Integrações (GitHub, Slack, Jira) | ❌ | ✅ | ✅ |
| SSO/SCIM, on-prem, SLA | ❌ | ❌ | ✅ |

## Segurança por padrão

- Nenhum segredo é enviado para a nuvem na varredura local.
- Relatório em arquivo nasce com permissão `0600`.
- Valores mascarados por padrão; exibir o segredo é opt-in.
- Sem seguir symlinks, sem executar conteúdo, sem `eval`.
- Limites de tamanho e de quantidade de arquivos contra arquivos hostis.
- Testes de redaction, symlink, binário e limites.

Leia a política de segurança em [`SECURITY.md`](SECURITY.md).

## Por que o código não é público?

O Argou é um produto comercial. O código-fonte fica em repositório privado para
proteger a propriedade intelectual e a vantagem competitiva. Clientes
Enterprise podem solicitar auditoria de segurança e revisão de código sob NDA.

Esta vitrine existe para mostrar o produto, publicar documentação e receber
feedback — **sem distribuir o código**.

## Roadmap público

- [ ] Baseline de achados e supressão auditável
- [ ] Varredura de histórico Git
- [ ] Políticas por time
- [ ] Integração nativa com GitHub Code Scanning
- [ ] Dashboard e relatório executivo
- [ ] SSO/SCIM e on-prem

## Quem é

Projeto criado por **StrangerKaio** como parte de uma jornada prática de
segurança defensiva, DevSecOps e Python. Foco em laboratório próprio e uso
autorizado. Nunca escaneie sistemas de terceiros sem permissão.

## Contato

- Feedback e pedidos: use a aba **Discussions** deste repositório.
- Segurança: siga [`SECURITY.md`](SECURITY.md), nunca abra issue pública.
- Acesso ao beta: abra uma Discussion com o título `Beta access`.

## Licença

O conteúdo desta vitrine (texto e imagens) é © 2026 StrangerKaio. O software
Argou é licenciado separadamente sob termos comerciais. **A versão final não é
gratuita.** Veja [`LICENSE`](LICENSE).
