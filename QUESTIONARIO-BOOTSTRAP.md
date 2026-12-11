# Questionário do bootstrap do produto

Responda antes de começar o bootstrap (CLAUDE.md, "Bootstrap do produto"). As respostas alimentam o product-spec (PROD-001), a decisão de stack (ADR-002), a Constitution §2 e a primeira feature (F-SETUP-V1).

**Como responder**
- Escreva logo abaixo de cada pergunta, na linha `>`. Texto curto basta.
- Não sabe? Escreva **"não sei"**. A pergunta vira um NEEDS_CLARIFICATION com dono, em vez de travar o trabalho.
- Tem um palpite, mas sem certeza? Escreva **"premissa: …"**. Ela fica registrada como premissa, para confirmar depois.
- Não se aplica? Escreva **"não se aplica"** e o motivo em uma frase.
- As perguntas marcadas com ★ mudam o desenho. Responda essas primeiro; as outras podem esperar.

| Bloco | Vai para |
|---|---|
| 1–3 | PROD-001 §1 Visão, §2 Públicos e jobs-to-be-done |
| 4–5 | PROD-001 §7 Roadmap, §8 Não-objetivos |
| 6 | PROD-001 §6 Métricas norte |
| 7–10 | ADR-002 (stack), Constitution §2 e §3, PROD-001 §5 |
| 8 | Também o subagente `juridico` e o `risk_tier` |
| 11 | Subagente `design` e PROD-001 §4 Princípios de design |
| 12 | Estágio (.claude/deploy-stage.json), plano do F-SETUP-V1 |
| 13 | PROD-001 §9 NEEDS_CLARIFICATION |

---

## 1. O produto e o problema

1.1 ★ Em uma ou duas frases: o que o produto faz e que problema resolve?
>

1.2 ★ O que acontece hoje, sem o produto? Qual é a dor concreta (tempo perdido, erro, custo, risco)?
>

1.3 Por que agora? O que mudou para isso valer a pena neste momento?
>

1.4 Como você descreveria o produto para quem usa, numa frase sem jargão técnico?
>

1.5 Há algum nome provisório? Ele usa alguma marca de terceiro?
>

## 2. Quem usa e quem decide

2.1 ★ Quem usa o produto no dia a dia? Liste os tipos de pessoa (perfis), não indivíduos.
>

2.2 Para cada perfil: o que ele precisa conseguir fazer (o job-to-be-done) e com que frequência?
>

2.3 Quem paga ou aprova o uso, se não for quem usa?
>

2.4 ★ Há perfis com permissões diferentes (administrador, operador, leitor, cliente final)? O que cada um pode e não pode fazer?
>

2.5 Quantas pessoas devem usar no início? E em um ano?
>

2.6 Há algum requisito de acessibilidade, idioma ou região (português só, vários idiomas, fuso horário, moeda)?
>

## 3. Alternativas e diferencial

3.1 O que essas pessoas usam hoje no lugar do produto (planilha, papel, WhatsApp, outro sistema)?
>

3.2 O que é ruim nessa alternativa e o que é bom nela, que o produto não pode perder?
>

3.3 Há concorrentes ou produtos parecidos? O que o seu faz de diferente?
>

## 4. Escopo da primeira versão

4.1 ★ Qual é o menor conjunto de funções que já resolve o problema para alguém de verdade? Liste-as em ordem de importância.
>

4.2 ★ Qual é o fluxo principal, passo a passo, do começo ao fim, do ponto de vista de quem usa?
>

4.3 O que acontece quando algo dá errado nesse fluxo (dado inválido, sistema externo fora do ar, pessoa sem permissão)?
>

4.4 O que vem depois da primeira versão? Liste em ordem, mesmo sem data.
>

4.5 Existe algum dado, processo ou sistema antigo que precise ser migrado ou importado?
>

## 5. O que fica de fora

5.1 ★ O que o produto não deve fazer, pelo menos na primeira versão?
>

5.2 Há algo que parece óbvio incluir, mas que você decidiu não fazer? Por quê?
>

5.3 Há algo que o produto nunca deve fazer, por regra de negócio, ética ou lei?
>

## 6. Como saber se deu certo

6.1 ★ Qual é o resultado que mostra que o produto funcionou (tempo economizado, erros evitados, vendas, uso recorrente)?
>

6.2 Como esse resultado pode ser medido? O produto precisa registrar algo para isso (eventos, contagens)?
>

6.3 Qual número seria um sucesso em 3 meses? E um fracasso?
>

## 7. Onde e como roda

7.1 ★ Onde a pessoa usa o produto: navegador, celular (Android, iOS), desktop, API para outros sistemas, linha de comando?
>

7.2 Precisa funcionar sem internet ou com conexão ruim?
>

7.3 ★ Como a pessoa entra: sem login, e-mail e senha, login social (Google, Microsoft), login da empresa (SSO)?
>

7.4 Há notificações (e-mail, push, SMS, WhatsApp)?
>

7.5 Há tarefas que rodam sozinhas, em horário marcado ou em segundo plano (relatórios, cobranças, sincronizações)?
>

## 8. Dados, privacidade e questões legais

8.1 ★ Que dados o produto guarda? Liste os principais (cadastro, pedidos, arquivos, mensagens...).
>

8.2 ★ Há dados pessoais? Há dados sensíveis (saúde, religião, biometria, menores de idade, dados financeiros, documentos)?
>

8.3 Por quanto tempo cada dado precisa ser guardado? O que acontece quando alguém pede para apagar a conta?
>

8.4 Há exigência legal ou contratual específica (LGPD, sigilo médico, regras fiscais, regras de loja de aplicativo, contrato com cliente)?
>

8.5 Há arquivos enviados por quem usa (fotos, PDFs, planilhas)? De que tamanho?
>

8.6 Quem dentro da equipe pode ver os dados de quem usa? Precisa de registro de quem acessou o quê?
>

8.7 O produto usa IA ou decisão automática que afete pessoas (aprovar, recusar, pontuar, recomendar)?
>

## 9. Integrações

9.1 ★ Com que sistemas externos o produto precisa conversar (pagamento, ERP, CRM, e-mail, mapas, IA, governo, bancos)?
>

9.2 Para cada um: já existe conta ou contrato? Há documentação da API? Há custo por uso?
>

9.3 O que o produto deve fazer se um desses sistemas estiver fora do ar?
>

9.4 O produto precisa oferecer uma API ou exportação para outros sistemas usarem?
>

## 10. Escala, operação e restrições técnicas

10.1 Quanto uso se espera no pico (pessoas ao mesmo tempo, operações por dia, volume de dados)?
>

10.2 Quanto tempo fora do ar é aceitável? Há horário em que ele não pode parar?
>

10.3 ★ Há tecnologia que a equipe já domina ou que é obrigatória (linguagem, framework, banco, nuvem)? E alguma que deve ser evitada?
>

10.4 ★ Onde vai hospedar (nuvem específica, servidor próprio, serviço gerenciado)? Já existe conta?
>

10.5 Qual é o orçamento mensal aproximado de infraestrutura e serviços?
>

10.6 Quem vai manter o projeto depois de pronto? Quantas pessoas e com que experiência?
>

10.7 Precisa de ambientes separados (desenvolvimento, homologação, produção)? Quem aprova uma publicação?
>

10.8 Precisa de backup? Em quanto tempo os dados precisam voltar depois de uma falha?
>

## 11. Aparência e experiência

11.1 Já existe identidade visual (logo, cores, fontes, manual de marca)?
>

11.2 Há referências de produtos cuja aparência ou usabilidade você gosta? O que agrada em cada uma?
>

11.3 Qual o tom dos textos da interface: formal, próximo, técnico?
>

11.4 Há telas ou fluxos já desenhados, rascunhados ou em protótipo?
>

## 12. Prazo, estágio e forma de trabalho

12.1 ★ Há uma data em vista? É para um teste com poucas pessoas, uso interno ou lançamento aberto?
>

12.2 Quando o produto vai receber dados reais ou pessoas de fora pela primeira vez?
>

12.3 Enquanto não há dados reais, o agente pode seguir sem perguntar o que é reversível (estágio "desenvolvimento"), ou deve perguntar sempre (estágio "beta", o padrão)?
>

12.4 Quem aprova os gates: G0 (produto), G1 (spec de cada feature) e G2 (decisões de arquitetura)? É sempre a mesma pessoa?
>

12.5 Onde o código vai ficar (GitHub, GitLab, outro)? Haverá CI e revisão de PR por outra pessoa?
>

## 13. Riscos e perguntas em aberto

13.1 O que mais pode dar errado neste produto (técnico, de negócio, legal)?
>

13.2 Que perguntas você ainda não sabe responder e quem poderia respondê-las?
>

13.3 Há algo importante que este questionário não perguntou?
>
