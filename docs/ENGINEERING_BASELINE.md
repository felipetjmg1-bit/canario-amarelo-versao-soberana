# Baseline de engenharia: Canário Amarelo Speckle BIM

> Registro técnico baseado no estado descrito no repositório; não constitui certificação ou validação externa.

## Identificação e maturidade
- **Projeto:** Canário Amarelo Speckle BIM
- **Maturidade observada:** Automação BIM em desenvolvimento
- **Responsável:** Impulso Digital Soluções em IA
- **Repositório:** https://github.com/felipetjmg1-bit/canario-amarelo-versao-soberana

## Escopo verificável
Função Speckle Automate que percorre hierarquia de objetos BIM, resume tipos e verifica heurística de atributo material. OpenAI é opcional; scripts de chat/mídia são fluxos separados.

## Arquitetura observável
Python; Speckle Automate; OpenAI opcional.

## Instalação e execução
Use os comandos e versões do [README](../README.md) e do lockfile/manifests. Não substituir dependências ou inventar comandos sem validar no ambiente do projeto.

## Plano mínimo de validação
Testar modelo com e sem atributos, coleções grandes, chave ausente e erro externo; validar sanitização de HTML/Markdown; confirmar comportamento do modo local.

## Segurança, privacidade e limites
Não chamar regra heurística de auditoria normativa; revisar dados BIM antes de enviá-los a serviço externo.

## Critérios para release
- [ ] Instalação limpa e build/testes reproduzidos.
- [ ] Fontes de dados, serviços externos e variáveis documentados.
- [ ] Dados simulados identificados na interface e na documentação.
- [ ] Acessibilidade, erros e limites testados.
- [ ] Changelog, versão e instruções de rollback atualizados.
- [ ] Evidências publicadas sem segredos ou dados sensíveis.

## Manutenção
Registrar alterações de arquitetura, comportamento e maturidade. Diferenciar planejamento, código implementado, testes executados e validação independente.
