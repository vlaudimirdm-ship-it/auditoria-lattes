# Armadilhas Técnicas da Plataforma Lattes (`wwws.cnpq.br`)

Comportamentos observados no editor web legado do Currículo Lattes que devem ser considerados durante a automação:

| Situação | Comportamento do Lattes | Como lidar com segurança |
|---|---|---|
| **Campos de *Formação Complementar* e *Formação Acadêmica*** | Os campos `Instituição` e `Curso` vêm `disabled` (travados por catálogo via ícone de lupa). | Não tentar editar diretamente nem recriar sem dados completos. Reportar ao usuário se houver erro de grafia travado. |
| **`Instituição` em *Formação Complementar*** | Obrigatória para salvar. `Carga Horária` é **opcional** (aceita em branco). | Nunca inventar `Instituição` ou `Carga Horária`. Se `Instituição` não constar no registro de *Eventos*, manter o evento intacto e pedir ao usuário. |
| **Aspas duplas (`"`) em títulos** | Campos de texto legados podem truncar o valor HTML ao salvar/reabrir quando há aspas duplas não escapadas; outros campos convertem `"` em `'`. | Preferir **aspas simples (`'`)** em subtítulos/títulos de eventos e apresentações, e sempre reabrir para conferir se não houve truncamento. |
| **Caracteres `?` quebrados** | Ocorrem ao colar aspas curvas (`“ ”`) ou travessão (`–`) do Word/PDF. | Substituir por aspas simples (`'`) ou hífen simples (`-`). |
| **Quebras de linha em *Outras informações*** | O formulário de *Atuação Profissional* pode remover `\n` ao salvar. | Usar espaços e pontuação clara (`;`, `.`, `:`) para manter legibilidade. |
| **Mudança de `Natureza` em *Bancas*** | Alterar `Natureza` (ex.: `Doutorado` → `Exame de qualificação de doutorado`) pode limpar o vínculo de `Instituição`/`Curso`. | Sempre re-selecionar e conferir `Instituição` e `Curso` antes de salvar, e reabrir após salvar para validar que todos os participantes permaneceram na ordem exata. |
| **Listas de eventos e bancas** | Botões e modais usam pop-ups antigos com `f_seq` por item. | Sempre confirmar o `f_seq`/título/ano exato do registro antes de clicar em `Excluir`. |
| **Sessão e envio (`pkg_publicar.mostrar_cv`)** | As alterações ficam em rascunho até clicar em **Enviar ao CNPq**. | Validar que o aviso em `Avisos` desapareceu e que *Última atualização* e *Última publicação* refletem a data atual. |
