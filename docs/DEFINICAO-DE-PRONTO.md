# Definição de "pronto" e regras de trabalho: Quill para Mac

Este arquivo é citado no `docs/AUTONOMOUS_WORK.md`. Nasceu do projeto Quill para Linux, onde a falta destas regras custou muitas voltas, muitas listas soltas e muito uso de tokens. Os pontos marcados **[Mac]** são específicos do Quill para Mac.

---

## 1. A regra de ouro

**"Pronto" é um número que a máquina mede, não uma frase que o agente diz.**
Uma só lista de pendências, gerada pelo CI a cada commit. Quando ela mostrar **0**, o programa está pronto pela definição do dono.

## 2. Definição objetiva de pronto (cada linha tem que ser verificável)

O Quill para Mac está pronto quando **todas** estas linhas forem verdadeiras e o CI estiver verde:

1. **Todo comando de menu do Notepad++ tem o resultado conferido** contra o código dele (não só "disparou sem quebrar"). Cada caso de teste guarda entrada e saída esperada, e a saída esperada cita o trecho do código do Notepad++ de onde veio.
2. **Zero diferença aberta** contra o Notepad++ (menus, atalhos, textos, comportamento).
3. **Todo atalho** do Notepad++ tem o equivalente no Mac, com a tecla traduzida de forma documentada **[Mac]** (Ctrl vira Cmd onde for convenção do Mac; o que não tiver equivalente está listado e justificado).
4. **Todas as opções de configuração** que o Notepad++ lê estão classificadas: implementada, exclusiva do Windows (citando o código) ou a fazer. Zero "a fazer".
5. **A API de plugins** que o Notepad++ define está completa ou cada exceção está justificada.
6. **Zero cenário sem teste**, exceto o que o dono excluiu por escrito (seção 8).
7. **O pacote que o usuário instala** é o que foi testado: instalado e aberto num macOS limpo, atualizado de uma versão para a seguinte, e desinstalado sem deixar lixo **[Mac]** (`.dmg`/`.app`, assinatura ad-hoc e instrução de `xattr` no README para o Gatekeeper; **sem notarização**, decisão do dono).
8. **CI verde** com os cenários realmente cobrados (seção 5).
9. **Defeitos achados pelos testes novos entram na lista como itens e são corrigidos.** O zero inclui eles.

Quanto falta para essa definição, em números, está sempre na seção 6 do arquivo gerado (seção 3 abaixo).

## 3. A lista única: `docs/COBERTURA.md`, gerada pelo CI

Um único arquivo, regenerado a cada commit na branch principal, nunca editado à mão. Todo o resto (PARITY, FULL_PARITY, auditorias, relatórios antigos) é histórico e tem um aviso no topo apontando para ele. **Nunca crie uma segunda lista de pendências.**

Enquanto o `COBERTURA.md` ainda não existir, `docs/FULL_PARITY.md` é a lista provisória. Quando o `COBERTURA.md` for criado, o `FULL_PARITY.md` ganha o aviso de histórico.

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
- **[Mac]** Retina e monitores com escalas diferentes, vários monitores, tela cheia nativa, barra de menus do sistema (menu do app: Sobre, Preferências, Sair), atalhos com Cmd, teclados internacionais e IME, arrastar e soltar, Spotlight/associação de arquivos, Apple Silicon (o MacBook do dono é M1; Intel não é testado), versões do macOS suportadas (liste quais), VoiceOver (o equivalente do leitor de tela que o Linux testou com Orca).
- **Todo defeito corrigido ganha um teste permanente**, e quem achou um defeito procura o **mesmo padrão** no resto do código antes de seguir.

## 5. O ambiente de teste é montado sozinho, no CI

"Não tenho o ambiente" nunca é motivo. Servidores (SFTP, FTPS), sistema limpo, tela virtual, leitor de tela, impressora virtual e o que mais for preciso são montados pelo próprio CI. Só fica sem teste o que for fisicamente impossível, e isso é dito **no começo**, não no fim.

- **[Mac]** Use os runners macOS do GitHub (confira as versões disponíveis; são Apple Silicon). Cada execução começa limpa: use isso para o teste de instalação.
- **[Mac]** Sem notarização (decisão do dono), a assinatura ad-hoc não depende de conta de desenvolvedor. Se um dia houver notarização, as credenciais da Apple ficam como segredos do repositório; até lá, o arquivo de cobertura declara "notarização: fora do escopo, decisão do dono".
- **[Mac]** Testes que só um Mac real faz (VoiceOver, modo escuro com troca real) vão para `docs/MAC_BATCH.md` e rodam de uma vez no MacBook do dono, de vez em quando. No CI, valem como aproximação, e o relatório diz "aproximação no CI" ou "testado no MacBook".
- O CI compara com o **Notepad++ do dia**: baixa o código dele, refaz as tabelas geradas (menus, atalhos, IDs) e fica vermelho sozinho se o original mudou.

## 6. Lições que custaram caro (leia antes de mexer no CI)

1. **Um `| tee` esconde falha.** Em passo de CI com pipe, use `set -o pipefail`. Por isso o CI "estava verde" com testes falhando.
2. **Toda etapa de CI tem `timeout-minutes`.** Log de execução em andamento ou cancelada não abre pela API (erro 404); sem limite, uma trava segura o job por meia hora e você fica sem saber onde parou. Etapas pequenas e nomeadas dizem onde está o problema.
3. **`timeout` sozinho não mata:** use `timeout -k 10 N`. E capture a saída para **arquivo**, não com `$(...)` (um processo filho que segure o pipe prende o script).
4. **Nunca escreva a expressão que manda o GitHub pular o CI no TEXTO de uma mensagem de commit.** O CI não rodou e se perdeu quase uma hora.
5. **`kill 0` mata o grupo inteiro de processos**, inclusive o próprio job. Só mate o PID que você criou.
6. **Um commit com muitas mudanças esconde qual quebrou.** Junte correções do **mesmo** assunto; não misture medição, infraestrutura e produto. (Os commits continuam pequenos; o envio ao CI é um push por bloco.)
7. **Não chute a causa.** Cada tentativa de "provável causa" sem evidência custou uma volta inteira de CI. Grave evidência (log verboso, estado do ambiente) e leia-a antes de corrigir.
8. **Evidência mostra que a hipótese estava errada, e tudo bem:** o gerador sugeria uma causa para o SFTP e o log desmentiu. Marque "provável" até confirmar.
9. **Antes de empurrar: `git pull --rebase`.** O CI grava commits de documentação na branch principal.
10. **Teste de resultado esperado errado passa e esconde defeito.** O resultado esperado vem **do código do Notepad++**, citado, e nunca do que o Quill já faz.
11. **Medição fraca engana:** um varrimento de comandos em documento vazio dizia que 256 comandos "não faziam nada". Meça sobre um documento de verdade.
12. **Trava de regressão que depende do ambiente** tem que saber do ambiente (a área de transferência não funciona em alguns compositores de teste).
13. **Outro chat/branch de trabalho:** não mexer, só ler. Traga o que for útil e **sem diagnósticos provisórios**.
14. **Compile e teste no CI**, não na máquina de quem está trabalhando e **[Mac]** nem no MacBook do dono (exceto o lote de testes locais descrito na seção 5), e no **alvo real** (no Linux o ambiente de desenvolvimento tinha um Qt mais novo que o do usuário e escondia erros). **[Mac]** Garanta que o CI usa a versão mínima do macOS e das ferramentas que o usuário terá.
15. **Leia só o fim do log do CI.** Aumente o trecho só se faltar o motivo. No fim de um CI vermelho, imprima a lista exata dos testes que falharam.

## 7. Como reportar

- Relatório **curto**, só no fim de cada bloco: feito, testado, **não testado e por quê**.
- Nada de "terminei" enquanto houver item sem teste. Nada de "CI verde" sem ter conferido o CI do commit certo.
- A resposta a "você testou tudo?" é **o arquivo `docs/COBERTURA.md`**, lido na hora, com os números dele; nunca a memória.
- **Bloco de trabalho** = grupo fechado de itens da mesma categoria (por exemplo, "os 14 comandos suspeitos" ou "até 30 casos de teste de resultado do mesmo grupo"), feito, validado pelo CI, commitado e relatado. Não há limite de blocos por sessão. Ao recomeçar, a sessão lê o `COBERTURA.md` antes de qualquer coisa.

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
| Notarização e Intel | decisão do dono | — | Fora do escopo, por escrito |

A coluna "Decisão do dono" é o que o dono excluiu da contagem **por escrito**, no próprio arquivo.

## 9. Prompt para o início de cada sessão de trabalho do Quill para Mac

Este prompt substitui o `CLAUDE.md`, que o projeto não usa. Quem começa uma sessão cola o texto abaixo ou cita o `docs/AUTONOMOUS_WORK.md`.

```
Leia docs/AUTONOMOUS_WORK.md e docs/DEFINICAO-DE-PRONTO.md antes de qualquer trabalho. O docs/COBERTURA.md é a ÚNICA lista de pendências: gerada pelo CI, nunca editada à mão, e o programa está pronto quando ele mostrar 0 itens (contando os defeitos que os testes novos acharem).
Mudança no gerador que reduza o que ele conta precisa de aprovação do dono. Resultado esperado de todo teste vem do código do Notepad++, citado. Não compile nem teste no computador de trabalho nem no MacBook do dono: use o CI. Nunca escreva a expressão de pular CI no texto de um commit. git pull --rebase antes de empurrar. Leia só o fim do log do CI. Relatório curto por bloco.
```
