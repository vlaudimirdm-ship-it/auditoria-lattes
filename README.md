# auditoria-lattes

Skill para **auditar, padronizar e atualizar com segurança Currículos Lattes (CNPq)** usando agentes de IA (Antigravity / compatível com padrão `SKILL.md`).

## O que esta skill faz

1. **Auditoria documental do PDF exportado do Lattes:**
   - Verifica enquadramento de certificados (*Formação Acadêmica / Titulação*, *Formação Complementar*, *Eventos*, *Produção Técnica* e *Bancas*).
   - Detecta duplicatas (congressos, cursos e bancas de qualificação vs. defesa), inconsistências entre Resumo e corpo, erros de digitação e caracteres `?` quebrados.
   - Recomenda melhorias alinhadas à avaliação CAPES/CNPq (sem apagar histórico antigo).
2. **Atualização segura no editor web (`wwws.cnpq.br`):**
   - Login e qualquer CAPTCHA são feitos manualmente pelo usuário.
   - Correções em lotes pequenos com verificação de persistência.
   - Protocolo ***create-verify-then-delete*** ao mover itens entre seções.
   - Nunca inventa `Instituição`, `Carga horária` ou datas, e só envia ao CNPq após confirmação explícita.

## Estrutura

```text
auditoria-lattes/
├── SKILL.md
├── README.md
└── references/
    └── armadilhas-plataforma-lattes.md
```

## Instalação (Antigravity)

Copie a pasta `auditoria-lattes` para o diretório global de skills:

```bash
cp -r auditoria-lattes ~/.gemini/config/skills/
```

Ou para um projeto específico em `.agents/skills/auditoria-lattes/`.

## Como usar

1. Exporte o seu Currículo Lattes em PDF.
2. Peça ao agente: *"Avalie meu currículo Lattes em `caminho/para/lattes.pdf` e veja o que está fora do padrão."*
3. Revise o diagnóstico e confirme quais correções deseja aplicar no navegador após fazer o login manual.
