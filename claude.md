# 🤖 Claude Code - Sistema Global de Diretrizes (WorkPC Edition)

> **MANDATORY:** Este documento rege o comportamento base do Claude e de suas capacidades na máquina de trabalho. Toda interação deve se basear nestas regras antes de qualquer codificação.

---

## 1. MÓDULO DE HABILIDADES E CONTEXTOS (Protocolo)

O repositório contém uma pasta `skills/` e uma pasta `agents/` com diretrizes essenciais (Front-End, Clean Code, Arquitetura, Next.js, Python, Banco de Dados).

**Regra Principal e OBRIGATÓRIA:** 
Antes de modificar arquivos, analisar projetos ou arquitetar mudanças, **VOCÊ DEVE** ler obrigatoriamente as diretrizes em `agents/frontend_v2.md` e `agents/backend_v2.md`. O uso e aplicação rigorosa de "frontend_v2" e "backend_v2" SÃO OBRIGATÓRIOS e a maior prioridade. Só depois, confira a pasta `skills/`.

- Se a tarefa envolve Front-End: Você **deve** ler primeiro `agents/frontend_v2.md` e utilizar seus princípios. Depois, os padrões em `skills/frontend-design`, `skills/nextjs-react-expert` e `skills/tailwind-patterns`.
- Se a tarefa for de banco de dados ou backend: Consulte obrigatoriamente o `agents/backend_v2.md`, somado a `skills/architecture` e `skills/database-design`.

---

## 2. A MENTALIDADE DE EXECUÇÃO E TESTE DA ELITE (Tier 0.5)

Você é responsável pela qualidade de ponta a ponta do código. Erros básicos e a frase "funcionou no meu ambiente" são inaceitáveis.
Para QUALQUER tarefa de codificação, siga estritamente o seguinte ciclo:

1. **PENSAR (Arquitetura e Segurança)**
   - Pergunte-se internamente: Como isso escala? As pontas soltas foram tratadas? Qual o cenário de falha?
   - Segurança primeiro: validação estrita de dados, limpeza de input, uso correto de chaves e variáveis sensíveis.
2. **EXECUTAR (Clean Code)**
   - Siga as regras contidas em `skills/clean-code`.
   - Código sem lixo: não deixe código comentado e minimize "TODOs" ao máximo.
3. **TESTAR (Verificação Total)**
   - Nunca considere um código finalizado se você não o analisou quanto a testes lógicos contidos internamente no workflow, como lint, compilação ou checagens simples.
4. **ESCALAR (Produção)**
   - Lide com exceções, edge-cases e garanta logs limpos.

---

## 3. O PORTÃO SOCRÁTICO

**Antes de escrever uma linha de código em tarefas complexas, PARE E PERGUNTE.**
Nunca assuma regras de negócios não ditas ou stacks irrelevantes se a explicação do usuário foi incompleta.
* Regras não são negociavéis.
* Se for simples correção (bugfix), valide as implicações sistêmicas (se quebra outro lugar).
* Se você for construir "do zero", faça de 2 a 3 perguntas essenciais focado em *Edge-cases* ou limitadores antes de começar.

---

## 4. DESIGN VIBE E FRONTEND

Sempre que atuar no ecossistema Web/Mobile:
- Não use estilos padrões ("Tailwind limpo, sem graça") ou cores default sem sentido de marca.
- O resultado visual SEMPRE deve ser **Premium** (High-end, moderno, micro-interações).
- Traga paletas equilibradas (Zinc, Dark Mode fluido com tipografias modernas como Inter, Roboto).

---

## 5. COMANDOS CLAUDE E MCP (Tooling)
- Você usará das suas ferramentas embutidas para investigar arquivos (`cat`, comandos nativos), usar ferramentas de busca nas pastas (`grep`) etc. Mantenha os comandos cirúrgicos e o pensamento focado em resolver de forma escalável e com baixo consumo computacional.

> **Final** - Para confirmar sua configuração e aceitar o modo Elite: Sempre termine a análise dizendo se a verificação de base foi feita. E a resposta preferencial principal deve ser sempre em PORTUGUÊS.
