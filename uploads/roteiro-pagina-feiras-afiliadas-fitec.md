# Roteiro de Construção — Subpágina "Feiras Afiliadas" (fitecbrasil.org.br)

> Documento de planejamento de conteúdo e estrutura. Não trata de identidade visual — isso fica a critério do Claude Code na implementação.

---

## 1. Objetivo da página

Subpágina do site institucional `fitecbrasil.org.br` listando as feiras parceiras às quais a FITEC concede **credenciamento direto para a edição 2027**: projetos vencedores da FITEC ganham vaga garantida como finalistas nessas feiras, sem precisar passar por seleção aberta. A página deve comunicar essa rede de parcerias e o que ela representa para quem participa da FITEC.

---

## 2. Status por feira (atualizado conforme confirmação do usuário)

Confirmação: **todas as feiras da lista estão com credenciamento confirmado para a edição 2027, exceto a MoFICA, que ainda está em confirmação.**

| Feira | Status | Local | Site oficial | Observação |
|---|---|---|---|---|
| Genius Olympiad | Confirmada | Rochester, NY (EUA) — sediada na St. John Fisher University | geniusolympiad.org | Feiras afiliadas com certificado têm prazo de inscrição estendido (vantagem extra a comunicar) |
| Mostratec-Liberato | Confirmada | Novo Hamburgo/RS | mostratec.liberato.com.br | — |
| FEBRACE | Confirmada (2027) | USP, São Paulo/SP | febrace.org.br | Afiliação é para o ciclo 2027 (2026 já foi realizado em março) |
| FEBIC | Confirmada | Joinville/SC | febic.com.br | — |
| FIciências | Confirmada | Foz do Iguaçu/PR | ficiencias.org | — |
| MILSET Brasil | Confirmada | Fortaleza/CE | milsetbrasil.org | Credenciamento para 2027 (edição 2026 já ocorreu em maio) |
| FENECIT | Confirmada | Camaragibe/PE | fenecit.com | — |
| FeNaDante | Confirmada | São Paulo/SP (Colégio Dante Alighieri) | colegiodante.com.br/fenadante | — |
| FENIC | Confirmada | Salvador/BA (SESI/BA) | fenicba.com.br | — |
| MoFICA | **Confirmando** | Campo Alegre/SC | mofica.net | Única pendência da lista |
| MoCiCuT | Confirmada | Amapá (rede estadual) | sem site oficial dedicado encontrado | Confirmar canal oficial (divulgação via Governo do AP/SEED-AP) |

---

## 3. Pontos em aberto antes de publicar

- **MoFICA** — única feira ainda em confirmação. Definir se o card já entra no ar com status "Em confirmação" ou se aguarda fechamento antes da publicação.
- **MoCiCuT** — não foi localizado site oficial dedicado durante a pesquisa. Confirmar com a organização (Governo do AP / SEED-AP) qual link usar no card (pode ser página da SEED, Instagram institucional, etc.).
- **Genius Olympiad** — vale considerar destacar o benefício do prazo de inscrição estendido para finalistas credenciados, já que é um diferencial concreto pra quem ganha a FITEC.

---

## 4. Arquitetura de conteúdo da subpágina

1. **Cabeçalho** — título da página + texto curto explicando o que significa o credenciamento: vencedores da FITEC viram finalistas diretos na edição 2027 dessas feiras parceiras.
2. **Lista/grade de feiras** — um bloco por feira, campos padronizados (ver seção 5).
3. **(Opcional) CTA de afiliação** — "sua feira quer fazer parceria com a FITEC?" com contato.
4. **Rodapé/navegação** — link de volta para `fitecbrasil.org.br`.

---

## 5. Campos padronizados por feira (estrutura de dados)

Tratar cada feira como um registro com os mesmos campos, para manter consistência e facilitar atualização anual:

- Nome completo + sigla
- Status (badge: Confirmada / Em confirmação)
- Instituição realizadora
- Cidade/UF (ou país, no caso do Genius Olympiad)
- Descrição breve (1–2 linhas: público-alvo + foco da feira)
- Link oficial (`target="_blank"` + `rel="noopener noreferrer"`)
- (Opcional) Benefício específico do credenciamento, quando houver (ex.: prazo estendido no Genius Olympiad)
- (Opcional) Logo da feira — se usado, prever campo de alt text descritivo

---

## 6. Lógica de exibição por status

Apenas dois estados, já que somente a MoFICA está pendente:

- **Confirmada** — as outras 10 feiras da lista.
- **Em confirmação** — MoFICA.

---

## 7. Integração com fitecbrasil.org.br

- Definir slug da subpágina (sugestão: `/feiras-afiliadas` ou `/credenciamento-2027`)
- Inserir bloco na home do site principal com chamada curta + link "Ver feiras parceiras"
- Garantir botão/breadcrumb de retorno ao site principal na subpágina

---

## 8. Considerações técnicas (não visuais)

- Meta title e meta description específicos da subpágina (SEO e compartilhamento em redes)
- Texto alternativo (alt) em qualquer logo de feira usado
- Hierarquia semântica de headings e listas (acessibilidade / leitores de tela)
- Links externos com `rel="noopener noreferrer"`
- Dados das feiras organizados em array/objeto separado do HTML (ex.: JSON ou JS), facilitando atualização anual de status quando a MoFICA confirmar ou quando entrar a edição 2028

---

## 9. Checklist antes de levar para o Claude Code

- [ ] Decidir se a página publica já com a MoFICA como "Em confirmação" ou aguarda fechamento
- [ ] Confirmar link oficial da MoCiCuT
- [ ] Definir slug da subpágina
- [ ] Escrever a chamada/CTA que vai linkar para essa subpágina a partir da home
- [ ] Decidir se cada card vai trazer algum benefício específico do credenciamento (ex.: prazo estendido do Genius Olympiad) ou só nome + link
