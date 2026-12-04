# Definição de "pronto" e regras de trabalho: Quill para Mac (versão 2)

Arquivo para colocar no repositório do Quill para Mac (sugestão: `docs/DEFINICAO-DE-PRONTO.md`) e citar no `CLAUDE.md`.
Nasceu do projeto Quill para Linux, onde a falta destas regras custou muitas voltas, muitas listas soltas e muito uso de tokens.
Esta versão 2 acrescenta as seções 10 a 13 (fases, divisão por modelo, ciclo das sessões e mais lições), aprendidas depois da primeira versão.
Ajuste os pontos marcados **[Mac]** à pilha do Quill para Mac (linguagem, toolkit, empacotamento).

---

## 1. A regra de ouro

**"Pronto" é um número que a máquina mede, não uma frase que o Claude diz.**
Uma só lista de pendências, gerada pelo CI a cada commit. Quando ela mostrar **0**, o programa está pronto pela definição do dono.

## 2. Definição objetiva de pronto (cada linha tem que ser verificável)

O Quill para Mac está pronto quando **todas** estas linhas forem verdadeiras e o CI estiver verde:

1. **Todo comando de menu do Notepad++ tem o resultado conferido** contra o código dele (não só "disparou sem quebrar"). Cada caso de teste guarda entrada e saída esperada, e a saída esperada cita o trecho do código do Notepad++ de onde veio.
2. **Zero diferença aberta** contra o Notepad++ (menus, atalhos, textos, comportamento).
3. **Todo atalho** do Notepad++ tem o equivalente no Mac, com a tecla traduzida de forma documentada **[Mac]** (Ctrl vira Cmd onde for convenção do Mac; o que não tiver equivalente está listado e justificado).
4. **Todas as opções de configuração** que o Notepad++ lê estão classificadas: implementada, exclusiva do Windows (citando o código) ou a fazer. Zero "a fazer".
5. **A API de plugins** que o Notepad++ define está completa ou cada exceção está justificada.
6. **Zero cenário sem teste**, exceto o que o dono excluiu por escrito (seção 8).
7. **O pacote que o usuário instala** é o que foi testado: instalado e aberto num macOS limpo, atualizado de uma versão para a seguinte, e desinstalado sem deixar lixo **[Mac]** (`.dmg`/`.app`, assinatura e notarização, Gatekeeper).
8. **CI verde** com os cenários realmente cobrados (seção 5).
9. **Defeitos achados pelos testes novos entram na lista como itens e são corrigidos.** O zero inclui eles.

Quanto falta para essa definição, em números, está sempre na seção 6 do arquivo gerado (seção 3 abaixo).

## 3. A lista única: `docs/COBERTURA.md`, gerada pelo CI

Um único arquivo, regenerado a cada commit na branch principal, nunca editado à mão. Todo o resto (PARITY, auditorias, relatórios antigos) é histórico e tem um aviso no topo apontando para ele. **Nunca crie uma segunda lista de pendências.**

O arquivo tem que ter, no mínimo:

- **Resumo em linguagem simples no topo:** "Faltam X itens: Y de código e Z de teste".
- **Todos os comandos de menu, um por linha**, com o estado: **(a)** resultado conferido contra o código do Notepad++, **(b)** só disparado sem quebrar, **(c)** pulado. Para (b) e (c): o motivo e o que um teste de resultado precisaria.
- **Os comandos que não produzem efeito observável**, classificados um a um: *legítimo* (diga qual precondição falta no documento de teste) ou *diferença contra o Notepad++* (cite o trecho do código dele).
- **Tudo que ficou sem teste**, com a **causa confirmada por evidência gravada pelo CI**, não suposta, e a **mudança concreta** que resolve. Se a causa é só hipótese, o arquivo diz "provável" e o que a confirmaria.
- **Diferenças conhecidas ainda abertas** contra o Notepad++.
- **Volume pendente em itens**, separando **código** de **teste**, e dizendo o que é **medido** e o que é **palpite**.
- **O que o arquivo NÃO mede** (seção 8), com o motivo e se conta ou não para o "completo".
- **A definição de pronto** e a distância dela, em números.

### Regra de integridade do zero
O número só vale se ninguém tirou itens da contagem:
1. Mudança no gerador que **reduza** o que ele conta precisa de aprovação do dono.
2. Toda classificação "só do Windows", "fora de escopo" ou "legítimo" **cita o trecho do código do Notepad++** que a justifica.
3. O arquivo só vale se gerado pelo CI.

## 4. Testar o que o usuário usa, não o build de desenvolvimento

- O instalador **real** (o artefato que será entregue) instalado e aberto numa máquina/CI **limpa**, sem nada do desenvolvimento.
- **Fora do padrão:** todos os idiomas (96 no Notepad++), todos os temas, claro e escuro, primeira execução sem configuração. Foi onde apareceram os piores defeitos no Linux.
- **Como usuário de verdade:** foco do teclado ao abrir, abrir arquivo pela linha de comando e pelo Finder, duplo clique e "Abrir com", atualizar de versão, desinstalar sem lixo, recuperar a sessão depois de uma queda (`kill -9`), arquivos grandes (inclusive 10 MB numa linha só), binários, codificações diferentes, nomes com acento, pasta sem permissão, disco cheio, sistema de arquivos só de leitura, arquivo apagado por fora, mil abas.
- **Acompanhar o sistema:** trocar o tema claro/escuro com o programa aberto.
- **[Mac]** Retina e monitores com escalas diferentes, vários monitores, tela cheia nativa, barra de menus do sistema (menu do app: Sobre, Preferências, Sair), atalhos com Cmd, teclados internacionais e IME, arrastar e soltar, Spotlight/associação de arquivos, Apple Silicon **e** Intel (binário universal ou dois), versões do macOS suportadas (liste quais), VoiceOver (o equivalente do leitor de tela que o Linux testou com Orca).
- **Todo defeito corrigido ganha um teste permanente**, e quem achou um defeito procura o **mesmo padrão** no resto do código antes de seguir.

## 5. O ambiente de teste é montado sozinho, no CI

"Não tenho o ambiente" nunca é motivo. Servidores (SFTP, FTPS), sistema limpo, tela virtual, leitor de tela, impressora virtual e o que mais for preciso são montados pelo próprio CI. Só fica sem teste o que for fisicamente impossível, e isso é dito **no começo**, não no fim.

- **[Mac]** Use os runners macOS do GitHub (confira as versões e arquiteturas disponíveis, Apple Silicon e Intel). Cada execução começa limpa: use isso para o teste de instalação.
- **[Mac]** Assinatura e notarização dependem de credenciais do dono (conta de desenvolvedor da Apple). Guarde-as como segredos do repositório; sem elas, declare isso como "sem teste" no arquivo de cobertura, com a causa.
- O CI compara com o **Notepad++ do dia**: baixa o código dele, refaz as tabelas geradas (menus, atalhos, IDs) e fica vermelho sozinho se o original mudou.

## 6. Lições que custaram caro (leia antes de mexer no CI)

1. **Um `| tee` esconde falha.** Em passo de CI com pipe, use `set -o pipefail`. Por isso o CI "estava verde" com testes falhando.
2. **Toda etapa de CI tem `timeout-minutes`.** Log de execução em andamento ou cancelada não abre pela API (erro 404); sem limite, uma trava segura o job por meia hora e você fica sem saber onde parou. Etapas pequenas e nomeadas dizem onde está o problema.
3. **`timeout` sozinho não mata:** use `timeout -k 10 N`. E capture a saída para **arquivo**, não com `$(...)` (um processo filho que segure o pipe prende o script).
4. **Nunca escreva a expressão que manda o GitHub pular o CI no TEXTO de uma mensagem de commit.** O CI não rodou e se perdeu quase uma hora.
5. **`kill 0` mata o grupo inteiro de processos**, inclusive o próprio job. Só mate o PID que você criou.
6. **Um commit com muitas mudanças esconde qual quebrou.** Junte correções do **mesmo** assunto; não misture medição, infraestrutura e produto.
7. **Não chute a causa.** Cada tentativa de "provável causa" sem evidência custou uma volta inteira de CI. Grave evidência (log verboso, estado do ambiente) e leia-a antes de corrigir.
8. **Evidência mostra que a hipótese estava errada, e tudo bem:** o gerador sugeria uma causa para o SFTP e o log desmentiu. Marque "provável" até confirmar.
9. **Antes de empurrar: `git pull --rebase`.** O CI grava commits de documentação na branch principal.
10. **Teste de resultado esperado errado passa e esconde defeito.** O resultado esperado vem **do código do Notepad++**, citado, e nunca do que o Quill já faz.
11. **Medição fraca engana:** um varrimento de comandos em documento vazio dizia que 256 comandos "não faziam nada". Meça sobre um documento de verdade.
12. **Trava de regressão que depende do ambiente** tem que saber do ambiente (a área de transferência não funciona em alguns compositores de teste).
13. **Outro chat/branch de trabalho:** não mexer, só ler. Traga o que for útil e **sem diagnósticos provisórios**.
14. **Compile e teste no CI**, não na máquina do Claude, e no **alvo real** (no Linux o ambiente de desenvolvimento tinha um Qt mais novo que o do usuário e escondia erros). **[Mac]** Garanta que o CI usa a versão mínima do macOS e das ferramentas que o usuário terá.
15. **Leia só o fim do log do CI.** Aumente o trecho só se faltar o motivo. No fim de um CI vermelho, imprima a lista exata dos testes que falharam.

## 7. Como o Claude deve reportar

- Relatório **curto**, só no fim de cada bloco: feito, testado, **não testado e por quê**.
- Nada de "terminei" enquanto houver item sem teste. Nada de "CI verde" sem ter conferido o CI do commit certo.
- A resposta a "você testou tudo?" é **o arquivo `docs/COBERTURA.md`**, lido na hora, com os números dele; nunca a memória.
- **Bloco de trabalho** = grupo fechado de itens da mesma categoria (por exemplo, "os 14 comandos suspeitos" ou "até 30 casos de teste de resultado do mesmo grupo"), feito, validado pelo CI, commitado e relatado. No máximo 2 blocos por sessão; a sessão seguinte recomeça do `COBERTURA.md`.
- Divisão por modelo: tarefas **mecânicas e fechadas** (com resultado esperado já escrito e citado) podem ir para um modelo menor; **diagnóstico, classificação e decisão de resultado esperado** ficam com o modelo mais forte.

## 8. O que o arquivo de cobertura não mede (declare sempre)

| O que não é medido | Por quê | Como passaria a ser medido | Conta para o "pronto"? |
|---|---|---|---|
| Defeitos que os testes novos ainda vão achar | só aparecem quando o teste existe | escrever os casos de resultado | **Sim**: viram itens |
| Opções de configuração (medidas por aproximação) | o nome pode ser outro | classificar uma a uma | **Sim** |
| Uso real pelo dono | não é automatizável | roteiro de aceitação manual | Decisão do dono |
| Aparência e alinhamento visual | o teste confere estado, não pixels | capturas de tela comparadas com referência | Decisão do dono |
| Hardware (impressora de papel, telas especiais) | o CI não tem o equipamento | roteiro manual | Decisão do dono |
| Outras versões do sistema além das listadas | o CI roda só as escolhidas | acrescentar ao CI | Decisão do dono |
| Desempenho em máquina fraca | o runner é rápido | limite de tempo por operação | Decisão do dono |

A coluna "Decisão do dono" é o que o dono excluiu da contagem **por escrito**, no próprio arquivo.

## 9. Prompt para colar no `CLAUDE.md` do Quill para Mac

```
Leia docs/DEFINICAO-DE-PRONTO.md e docs/COBERTURA.md. O COBERTURA.md é a ÚNICA lista de pendências: gerada pelo CI, nunca
editada à mão, e o programa está pronto quando ele mostrar 0 itens (contando os defeitos que os testes novos acharem).
Mudança no gerador que reduza o que ele conta precisa de aprovação do dono. Resultado esperado de todo teste vem do código
do Notepad++, citado. Não compile nem teste na máquina do Claude: use o CI. Nunca escreva a expressão de pular CI no texto
de um commit. git pull --rebase antes de empurrar. Leia só o fim do log do CI. Relatório curto por bloco.
```


---

## 10. Duas fases: primeiro o zero, depois a "segunda temporada"

- **Fase 1:** o `COBERTURA.md` chega a **0 itens** (seção 2 acima). Esta é a definição de pronto do dono e **não muda no meio do caminho**.
- **Fase 2 (segunda temporada):** só começa depois do zero e **não conta para ele**. Fica como **uma seção do próprio `COBERTURA.md`**, nunca como outra lista. Técnicas que acham defeito **sem teste de resultado**:
  - **AddressSanitizer e UBSan** rodando o autoteste (passo novo no CI): acham uso de memória liberada, estouro de buffer e comportamento indefinido. No Linux, um defeito assim (o autoteste usando um editor já fechado) foi achado por uma pilha de erro com símbolos, não por teste de resultado. **[Mac]** Use também o Thread Sanitizer se houver concorrência, e o Instruments/`leaks` para vazamento.
  - **Teste de estresse:** abrir e fechar milhares de vezes, arquivos de 100 MB, mil abas, com limite de memória e de tempo.
  - **Arquivos aleatórios (fuzzing simples):** abrir bytes inválidos e exigir que o programa continue de pé.
  - **Queda e recuperação em laço:** `kill -9` em momentos diferentes e conferir a sessão.
  - O que a Fase 2 achar entra numa lista própria dessa seção, para não mover a definição da Fase 1.
- **Enquanto isso, o dono já pode usar o programa.** Queda durante o uso real é justamente o que a Fase 2 caça: o dono anota o que estava fazendo e conta.

## 11. Dividir o trabalho entre um modelo menor e um modelo forte

Não prometa um modelo menor para o que depende de julgamento. No Linux, a primeira estimativa foi "71 comandos seguros para o modelo menor"; olhando a lista real, eram **19** (cerca de 5% dos 341 casos). **Conte pela lista real, nunca pela categoria.**

- **Modelo menor (rápido e barato):** só tarefas **mecânicas e fechadas**, em que o **resultado esperado já está escrito** no documento da tarefa, tirado do código do Notepad++. Ele só transforma isso em teste, no molde dado.
- **Modelo forte:** decide o resultado esperado, diagnostica CI vermelho, classifica opções de configuração, investiga comandos suspeitos, confere auditorias antigas e escreve os documentos das tarefas.
- **Regras do modelo menor (escreva-as no documento dele):**
  1. Não muda código do produto, nem o CI, nem o gerador de cobertura.
  2. Escreve os testes só no arquivo de testes, num ponto de ancoragem indicado.
  3. **Se um teste novo falhar no CI, ele NÃO muda o resultado esperado e NÃO conserta o produto:** tira o teste do commit e avisa. Pode ser defeito do produto.
  4. Um commit só, com todos os testes que passaram. `git pull --rebase` antes de empurrar. Leia só o fim do log.
  5. CI verde? Para. Não começa nada novo.
- **Cuidado que custou caro:** o teste que falha e é retirado **some** da lista se o aviso ficar só no chat ou na mensagem do commit. Para isso não se perder, o modelo menor deve **gravar o caso falho num arquivo** (`docs/DIVERGENCIAS.md`: comando, resultado esperado, o que o CI mostrou) e o gerador de cobertura deve contar cada divergência como item de código a investigar. (No Linux isso ainda não estava feito: foi preciso copiar o aviso à mão.)
- **O modelo menor trabalha em branch própria.** Antes de juntá-la na principal, olhe o diff: tem que ser **só arquivo de teste**, sem código do produto. Só depois junte.
- O tamanho de um "bloco" (seção 7) foi aprovado pelo dono em **até 30 casos de teste do mesmo grupo**; ajuste para o Mac se quiser.

## 12. Ciclo das sessões (para o dono não ter que adivinhar nada)

1. **Abra a sessão do modelo menor primeiro** e a do modelo forte depois: as duas mexem no mesmo arquivo de testes, e rodar juntas gera conflito.
2. **Mensagem de abertura da sessão do modelo menor:** "Leia o CLAUDE.md e o docs/SESSAO-MODELO-MENOR.md. Faça só o que ele manda, em um commit só. Não mude código do produto. Se um teste falhar no CI, tire-o do commit e me avise; não mude o resultado esperado."
3. **Mensagem de abertura da sessão do modelo forte** (cole inteira; o aviso do rebase é a segunda linha):
   ```
   Leia o CLAUDE.md e o docs/SESSAO-MODELO-FORTE.md.

   Antes de qualquer coisa: git pull --rebase. O modelo menor pode ter mexido no arquivo de testes e o CI
   grava commits de docs na principal.

   Depois leia o docs/COBERTURA.md (só o resumo do topo, a seção de pronto e a do que não é medido; o resto é tabela longa).

   Comece pelo item 1 do SESSAO-MODELO-FORTE.md. Esse é UM bloco. No máximo 2 blocos nesta sessão.
   Ao terminar: relatório curto (feito, testado, não testado e por quê) e pare.

   Não compile nem teste aqui: use o CI. Antes de empurrar: git pull --rebase. Nunca escreva a expressão de
   pular CI no texto de um commit. Leia só o fim do log do CI.
   ```
4. **O texto das sessões não leva números** (eles envelhecem): a sessão os lê do `COBERTURA.md`.
5. **Esforço do modelo:** baixo serve para o modelo menor (tarefa mecânica, o CI confere); para o modelo forte, **médio**, porque ali há decisão e um erro de julgamento custa uma volta de CI e um teste com resultado errado. (Isto é palpite, não medido.)
6. **O gasto de tokens** vem sobretudo do tamanho da conversa: cada resposta reenvia o contexto todo. Sessões longas ficam caras; por isso o limite de **2 blocos por sessão** e o recomeço a partir do `COBERTURA.md`.
7. **O dono decide e aprova antes de subir** o que muda regras, o gerador ou o CI. O Claude mostra, o dono diz "pode subir".

## 13. Mais lições (além da seção 6)

16. **Não use `[skip ci]`... nem cite a expressão.** (Repetida de propósito: foi o erro mais caro em tempo parado.)
17. **Um comando que vai para segundo plano pode terminar sem ter feito o `push`.** Depois de empurrar, confira no remoto (`git fetch` e `git status`) em vez de supor.
18. **Quem escreve o gerador não pode reduzir a contagem sozinho.** O número só vale com aprovação do dono para qualquer mudança que reduza o que se conta.
19. **A causa que o gerador sugere pode estar errada.** Marque "provável" até a evidência confirmar, e grave no CI a evidência que confirmaria (log verboso, estado do ambiente).
20. **Quem acha defeito por uma técnica diferente (sanitizador, pilha de erro) acha outro tipo de defeito.** Não espere que teste de resultado ache tudo: planeje a Fase 2.
21. **Passe o que for útil de outra branch, sem os diagnósticos provisórios**, depois de olhar o diff e com a aprovação do dono.
22. **Procedimento do CI que grava de volta no repositório:** use `git pull --rebase --autostash`, tente algumas vezes e **falhe de forma visível** se não conseguir. Um laço que termina "com sucesso" mesmo sem ter gravado esconde o erro.
23. **Gestos do usuário que nenhum comando de menu cobre ficam sem teste se ninguém os simula.** No Linux, arrastar um arquivo da pasta para o editor não abria o arquivo, e o autoteste não pegou porque só disparava comandos de menu. Causa provável (não confirmada): o componente de edição recebe o evento de arrasto primeiro e o consome antes da janela. **[Mac]** Teste explicitamente: arrastar arquivo do Finder para a janela, para o ícone do Dock e para a área do editor; arrastar pasta; arrastar vários arquivos; abrir por "Abrir com" e por duplo clique. Simule o evento de soltar no teste automático e confira que as abas abriram.
24. **Arquivos instalados por `.deb` (e equivalentes) declaram dependências, e o gerenciador baixa o que falta.** Isso é esperado e foi testado num sistema limpo. **[Mac]** O equivalente é o `.app` autocontido: empacote as bibliotecas dentro dele e confira num macOS limpo, sem Homebrew nem nada do desenvolvimento.
25. **O dono acha defeitos de uso real que o CI não acha.** Todo defeito achado por ele entra na lista única como item (defeito e teste faltando) e é corrigido com teste permanente, no mesmo bloco de trabalho dos itens parecidos.
26. **Abrir um arquivo tem que escolher a linguagem pela extensão, colorir e marcar o item no menu.** No Linux, um `.js` abria como texto simples e o menu Language não marcava o tipo; só ao escolher a linguagem à mão as cores apareciam. **[Mac]** Teste: abrir um arquivo de cada extensão que o Notepad++ conhece e conferir a linguagem ativa, o item marcado no menu e que há estilos aplicados no texto.
27. **Texto do app que não passa pela tradução fica em inglês no idioma do usuário.** No Linux, o submenu "More" e várias Preferências ficaram sem tradução em português. **[Mac]** Teste automático: abra menus, diálogos e Preferências em cada idioma e liste toda palavra que ficou em inglês.
28. **Menus: cada item aparece uma vez só e o clique tem efeito.** No Linux, "Normal text" apareceu duplicado e não fazia nada. **[Mac]** Teste: percorrer todos os menus, falhar em item duplicado e em clique sem efeito. Inclua o menu de plugins e o efeito de cada comando de plugin (por exemplo, comparar deixa os dois documentos lado a lado e as diferenças marcadas).
29. **Defeitos do dono ficam num arquivo de entrada** (`docs/DEFEITOS-DO-DONO.md`) que o gerador do COBERTURA lê e conta, em vez de uma segunda lista de pendências.
