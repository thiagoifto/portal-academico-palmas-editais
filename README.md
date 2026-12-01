# portal-academico-palmas-editais
Dados públicos dos Editais do Portal de Serviços Acadêmicos — IFTO Campus Palmas.

## Papel (EDI-02, preparado; produção ainda não usa este repositório)

| Ramo | Uso | Validação |
|---|---|---|
| `main` | **Fonte futura de produção.** O Portal só lê este ramo quando a variável `EDITAIS_FONTE_OFICIAL=1` for definida no Cloudflare, por decisão da GEAE. Até lá, a produção continua usando o `data/editais.json` do próprio Portal | `verificar-conteudo.py . --producao`: domínios oficiais, sem dados pessoais, sem conteúdo fictício e **sem marcas de prévia** |
| `previa` | Prévia de homologação (R4.16-E2) | `verificar-conteudo.py .` |
| ramo com o mesmo nome de um ramo do Portal | Prévia pareada: a prévia do Cloudflare daquele ramo do Portal lê o `editais.json` daqui | idem |

**Contingência:** se a `main` deste repositório estiver indisponível ou o arquivo for recusado pelo validador do Portal (`validar-editais.py --producao`), o build do Portal mantém o `data/editais.json` aprovado e versionado no Portal. A produção nunca fica sem editais.

**Fluxo:** fontes oficiais → coleta assistida (`scripts/editais-coleta.py`, no Portal) → fila de curadoria → conferência no PDF oficial → aprovação da GEAE → `editais-curadoria.py publicar --registro` → `editais-integrador.py exportar --modo producao` → PR para a `main` deste repositório, junto com a PR do Portal. Nada é publicado sem aprovação institucional.

Não armazenar aqui listas nominais, dados pessoais nem credenciais. Os documentos oficiais ficam nos sites do IFTO; este repositório guarda só metadados e links.
