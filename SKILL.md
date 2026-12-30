---
name: auditoria-lattes
description: >-
  Audita, padroniza e corrige currículos da Plataforma Lattes (CNPq) a partir do
  PDF exportado e, opcionalmente, executa ajustes seguros no editor web
  (wwws.cnpq.br) após login manual do usuário. Use quando o usuário pedir para
  avaliar, revisar, limpar, reorganizar certificados/bancas ou atualizar seu
  Currículo Lattes.
---

# Auditoria e Atualização Segura de Currículo Lattes

Workflow completo em duas fases: **(1) Auditoria documental do PDF** e **(2) Correção assistida no editor web do CNPq**, sempre com segurança de dados e sem inventar informações acadêmicas.

> [!IMPORTANT]
> **Regras de ouro:**
> - **Nunca** resolva ou contorne CAPTCHA/login — o usuário sempre autentica manualmente no navegador.
> - **Nunca** invente `Instituição`, `Carga horária`, datas ou títulos de atas. Se um campo obrigatório faltar, pause e pergunte.
> - **Nunca** exclua ou sobrescreva dados sem confirmação explícita do usuário.
> - **Nunca** clique em **Enviar ao CNPq** sem autorização explícita ao final.

---

## Fase 1 — Auditoria do PDF do Currículo Lattes

1. **Ler o PDF completo** (camada de texto de todas as páginas).
2. **Classificar certificados pelas regras de enquadramento:**
   - **Formação > Formação Acadêmica / Titulação:** Graduação, Residência Médica, Especialização *lato sensu* (360h+), Mestrado e Doutorado.
   - **Formação > Formação Complementar:** cursos técnicos, de idiomas, extensão universitária, aperfeiçoamento e cursos independentes de curta duração (com certificado próprio).
   - **Eventos > Participação em eventos:** congressos, simpósios, palestras, oficinas e minicursos *dentro* de eventos/congressos (pré/pós-congresso).
   - **Produção Técnica > Curso de curta duração ministrado:** turmas em que o titular atuou como **instrutor/docente** (não lançar cada turma ministrada como *Formação Complementar*).
   - **Bancas > Participação em bancas de trabalhos de conclusão:**
     - Residência médica/especialização → *Monografias de cursos de aperfeiçoamento/especialização* (nunca em *TCC de graduação*).
     - Qualificação ≠ Defesa → conferir se duas entradas com títulos parecidos são etapas distintas (anos/naturezas diferentes) antes de tratar como duplicata.
3. **Checklist de qualidade e profissionalismo:**
   - **Consistência Resumo × Corpo:** anos de conclusão, titulações, CRM/RQE e vínculos.
   - **Duplicatas:** cursos, congressos e bancas repetidas (comparar título, ano, portaria e membros).
   - **Erros de codificação e digitação:** caracteres `?` no lugar de travessões/aspas curvas, erros ortográficos, vírgulas/pontos extras, prefixos (`Dr `) em nomes de orientadores, placeholders (`# 0000`, letra `O` no lugar de `0`).
   - **Limpeza de textos longos:** espaços colados em *Atuação Profissional* e *Outras informações*, e trechos redundantes (`Situação`, `Natureza`, `Integrantes`) copiados dentro do campo *Descrição* de Projetos de Pesquisa.
   - **Avaliação CAPES/CNPq:** orientar o usuário a **não apagar histórico antigo** (avaliações filtram por janela de 4–5 ou 10 anos). Priorizar melhorias de alto impacto nos últimos 5 anos: **ORCID**, **DOIs**, **Produção Técnica** e padronização de *Nome em citações bibliográficas*.
4. **Apresentar o diagnóstico organizado** separando:
   - **Correções seguras** (digitação, acentos, `?`, espaços, duplicação de texto em descrição).
   - **Itens que exigem confirmação do usuário** (datas divergentes, exclusão de duplicatas, movimentação de itens com campos faltantes).

---

## Fase 2 — Execução Segura no Editor Web (`wwws.cnpq.br`)

1. **Login manual:** abrir `https://lattes.cnpq.br/`, acessar *Atualizar currículo* e pausar na tela de login (`login.cnpq.br`) para que o usuário entre manualmente (CPF, e-mail ou gov.br).
2. **Aplicar correções em lotes pequenos e seguros** (primeiro texto/formatação, depois movimentações/exclusões confirmadas):
   - Consultar as limitações técnicas do sistema legado em [armadilhas-plataforma-lattes.md](./references/armadilhas-plataforma-lattes.md).
   - Salvar cada formulário, aguardar a confirmação (`Sucesso: A operação foi realizada com sucesso!`) e reabrir o item para validar persistência.
3. **Ao mover registros entre categorias (protocolo *create-verify-then-delete*):**
   1. Abrir o item original e copiar **todos** os campos (título, ano, país, idioma, instituição, curso, ordem exata dos participantes da banca, portaria em *Outras informações*).
   2. Criar e **salvar** o novo registro na categoria de destino (ou editar `Natureza` in-place se o formulário permitir sem perder dados).
   3. Reabrir o novo registro e **verificar persistência completa**.
   4. **Somente depois** excluir o registro antigo e conferir na lista atualizada.
4. **Ao deduplicar registros:**
   - Abrir **ambas** as entradas e comparar campo a campo.
   - Mesclar no registro mantido qualquer informação útil presente apenas na cópia (ex.: `Classificação do evento`, `Cidade`, `Outras informações`, `Portaria`).
   - Excluir apenas a cópia confirmada pelo usuário e validar na lista atualizada.
5. **Publicação:**
   - Após concluir os lotes aprovados, informar que as alterações estão salvas como rascunho.
   - Só clicar em **Enviar → Enviar ao CNPq** após confirmação explícita do usuário.
   - Se surgir CAPTCHA no envio, pausar imediatamente para conclusão manual.
   - Verificar se o aviso *"Existem alterações realizadas em seu currículo que ainda não foram enviadas ao CNPq"* desapareceu.
