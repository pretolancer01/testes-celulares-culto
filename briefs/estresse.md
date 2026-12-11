# Brief: TESTE DE ESTRESSE — Culto Administrativo (demonstração, dados fictícios)

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only what is below changes.

**Write `report.md` and every text in `findings.json` in Brazilian Portuguese.**

## O sistema
Sistema web de uma igreja para o "culto administrativo" anual: em cada congregação decide-se se o
dirigente do ano anterior **Fica** ou **Sai** (vaga), escolhe-se dirigente para as vagas, definem-se
líderes de departamentos, registram-se **promoções** e imprime-se o documento do púlpito.
É uma **demonstração**: nomes fictícios, tudo fica só neste aparelho. Pode estragar à vontade.

## Como entrar
Se aparecer o campo de código, toque em "Sou o editor: entrar com e-mail e senha".
e-mail `elias@exemplo.com`, senha `demo1234`. Não crie contas.

## Seu objetivo NESTE teste (vale mais que o `goal` da persona)
Tente **quebrar o sistema**, mantendo o jeito da sua persona. Faça o máximo possível destas coisas:
1. **Toques repetidos e rápidos**: o mesmo botão 5–10 vezes seguidas (Fica, Sai/Vaga, Desfazer,
   Promover, Adicionar líder, Próximo do púlpito, abas). Toque duplo. Toque em dois botões em seguida sem esperar.
2. **Desfazer em série**: faça várias ações e toque Desfazer muitas vezes; depois confira se os números
   do Resumo batem com o que aparece em Congregações e Dirigentes.
3. **Trocar de aba no meio da ação**: com a lista de nomes aberta, com um diálogo aberto, com texto digitado.
4. **Textos extremos** em todos os campos (busca, dirigente, líder, cadastro de obreiro, anotação, nome
   de congregação): 200+ caracteres, só espaços, emojis 🙏🔥, acentos, aspas "'<b>teste</b>, números, `;`.
5. **Recarregar a página** (reload) logo depois de uma ação e ver se ela ficou gravada; voltar/avançar do navegador.
6. **Girar a tela** (retrato ↔ paisagem) várias vezes no meio do trabalho, se a ferramenta permitir.
7. **Volume**: decida todas as congregações, desfaça, decida de novo; cadastre vários obreiros; adicione
   muitos líderes num departamento; abra e feche o modo púlpito várias vezes e vá até o fim dele.
8. Pode usar "Recomeçar" (aba Mais) uma vez, no fim. Não use "Sair" nem "Apagar todos os códigos".

## O que relatar (do mais grave ao menos grave)
- Travamento, tela branca, erro, dado perdido, número que não bate, ação duplicada, Desfazer que não volta tudo,
  texto que quebra o layout, nome com código HTML aparecendo errado, lentidão perceptível (diga quantos segundos).
- Para cada problema: passos exatos para repetir, captura, o que aconteceu e o que deveria acontecer.
