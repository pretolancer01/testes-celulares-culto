# Brief: Culto Administrativo (demonstração, dados fictícios)

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only what is below changes.

**Write `report.md` and every text in `findings.json` in Brazilian Portuguese.**

## O sistema
Sistema web de uma igreja para o "culto administrativo" anual: em cada congregação
decide-se se o dirigente do ano anterior **Fica** ou **Sai** (a congregação fica **vaga**),
escolhe-se dirigente para as vagas, definem-se líderes de departamentos, registram-se
**promoções** de obreiros (ex.: Diácono → Presbítero) e imprime-se o documento lido no púlpito.
Os usuários são pessoas simples, muitas idosas, quase sempre no **tablet** ou no celular.

Esta é uma **demonstração**: todos os nomes são fictícios e tudo fica só neste aparelho.

## Como entrar
Na tela de entrada, se aparecer o campo de código, toque em
"Sou o editor: entrar com e-mail e senha". Use:
- e-mail: `elias@exemplo.com`
- senha: `demo1234`

Isso não é uma conta real: é o login da demonstração. Não crie contas.

## O que olhar com atenção
1. O objetivo da sua persona (personas.json, `goal`).
2. Texto cortado, espremido ou sobreposto; botões pequenos demais para o dedo;
   algo escondido pelo teclado; rolagem para o lado.
3. Se cada ação dá retorno claro (aviso na tela) e se **Desfazer** volta tudo.
4. Palavras confusas para uma pessoa simples.
5. Abas: Resumo, Congregações, Obreiros, Dirigentes, Departamentos, Mais.
   O modo púlpito (aba Dirigentes ou Mais → Imprimir) mostra um item por vez em letra grande.

Não use "Recomeçar", "Restaurar backup", "Apagar todos os códigos" nem "Sair",
a não ser que seja o objetivo da sua persona.
