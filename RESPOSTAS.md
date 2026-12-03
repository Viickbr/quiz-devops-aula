# Respostas da aula guiada

**Equipe:** Equipe Quiz Cloud e DevOps

**Integrantes:** Augusto Reis Marques Rego, Elton Gonçalves De Brito Filho, Erick Michel Andrade Machado, Marlon Santos do Rosário, Vinícius Souza França, Vitória Maria Brandão Machado e Yago Santana

**Repositório:** https://github.com/Viickbr/quiz-devops-aula

**Endereço publicado:** https://viickbr.github.io/quiz-devops-aula/

Responda Q01 a Q22 em equipe. Cada integrante deve registrar suas respostas próprias a Q23 e Q24. Registre previsões antes de executar e use a linha Observação após o resultado.

---

## Etapa 01 Preparação do projeto e das contas

### Q01

Se queremos automatizar os testes e disponibilizar o site por um endereço, qual responsabilidade cabe ao GitHub Actions e qual cabe ao GitHub Pages?

**Resposta:** O GitHub Actions vai automatizar a execução dos testes e o GitHub Pages irá hospedar e disponibilizar o endereço público do site.

**Observação após a execução:** Confirmado; o repositório público foi criado na branch `main` e preparado para receber a automação do Actions e a publicação via Pages.

### Q02

Que problema operacional pode ocorrer se cada integrante publicar uma cópia diferente do código sem registrar a versão utilizada?

**Resposta:** Pode ocorrer conflito de versionamento, perda de código, sobrescritas de alterações e falta de rastreabilidade sobre qual versão está no ar.

**Observação após a execução:** Centralizar o código em um único repositório com histórico de commits evita divergências entre os integrantes.

**Evidência:**
* **Repositório:** https://github.com/Viickbr/quiz-devops-aula
* **Branch:** `main`

---

## Etapa 02 Código inicial e primeiro commit

### Q03

Que informação o commit registra para que outra pessoa consiga localizar esta entrega depois?

**Resposta:** O identificador único (hash SHA), a mensagem do commit, as alterações realizadas nos arquivos e as informações de autor, data e hora.

**Observação após a execução:** O commit ficou registrado no histórico da branch `main`, permitindo localizar exatamente essa entrega inicial.

### Q04

O que pode acontecer com nosso pipeline se site/index.html ficar dentro de projeto_inicial/site/index.html no repositório?

**Resposta:** O pipeline falha, pois perde a referência dos caminhos configurados na raiz (`package.json` para rodar `npm test` e `./site` para empacotar a publicação).

**Observação após a execução:** Os arquivos foram enviados preservando `package.json` na raiz e `site/index.html` dentro da pasta `site`.

**Evidência:**
* **Mensagem do commit:** `Cria primeira versao do quiz`
* **Identificador curto:** `1b002d6`

---

## Etapa 03 Mudança identificável e histórico

### Q05

Se uma execução futura apresentar um erro, por que devemos anotar o identificador do commit associado a ela?

**Resposta:** Para que a revisão exata que causou o erro seja localizada no histórico, inspecionada e corrigida rapidamente.

**Observação após a execução:** Cada commit no histórico mostra exatamente qual linha foi removida e qual foi adicionada.

### Q06

A mudança do título já iniciou algum teste automático neste momento? O que ainda precisamos configurar?

**Resposta:** Ainda não foi iniciado nenhum teste automático, pois ainda é necessário estruturar os arquivos de teste no projeto e configurar o workflow YAML do GitHub Actions.

**Observação após a execução:** A alteração foi salva no histórico sem disparar execuções automáticas.

**Evidência:**
* **Mensagem do commit:** `Personaliza titulo do quiz`
* **Diferença entre as versões:** A segunda versão altera apenas o texto da tag `<h1>` em `site/index.html` para `Quiz Cloud e DevOps da equipe`, mantendo todo o restante da estrutura inalterado.

---

## Etapa 04 Regra de negócio que será protegida

### Q07

Por que executar testes sobre a mesma função utilizada pela interface ajuda a verificar a versão que vamos publicar?

**Resposta:** Porque o teste automatizado valida diretamente a mesma lógica (`calcularPontuacao`) usada pela página, garantindo que o pipeline verifique o código real que será entregue ao usuário.

**Observação após a execução:** Confirmado em `site/app.js` que a interface importa e chama `calcularPontuacao` de `site/pontuacao.js`.

### Q08

Defina o resultado esperado para três acertos e para nenhuma resposta marcada. Qual regra sustenta sua previsão?

**Resposta:** O resultado esperado é `3` pontos para três acertos e `0` pontos para nenhuma resposta marcada. A previsão é sustentada pela condição `if` dentro de `calcularPontuacao`, que só incrementa `pontos += 1` quando a resposta não é `null`, não é `undefined` e é estritamente igual (`===`) ao gabarito na mesma posição.

**Observação após a execução:** No exemplo `[0, 2, 3]` contra `[0, 1, 2]`, apenas o índice `0` coincide, resultando em `1` ponto.

**Evidência:**
* **Resultados previstos:** `3` pontos (três acertos) e `0` pontos (nenhuma resposta marcada)
* **Caminho da função:** `site/pontuacao.js` (`calcularPontuacao`)

---

## Etapa 05 Testes automatizados e comando do projeto

### Q09

Qual é a sequência entre npm test, package.json e os arquivos de teste?

**Resposta:** Executa-se o comando `npm test` no terminal, que consulta o script `"test": "node --test"` definido no `package.json`, o qual por sua vez aciona o executor nativo do Node.js para localizar e rodar os arquivos de teste (`tests/pontuacao.test.js`).

**Observação após a execução:** A estrutura foi criada com `tests/pontuacao.test.js` e `package.json` configurado com `"type": "module"` e `"test": "node --test"`.

### Q10

Se o runner executar zero testes e terminar sem erro, isso é evidência suficiente para liberar a versão? O que você conferiria?

**Resposta:** Não, zero testes executados com saída sem erro não é evidência suficiente para liberar a versão. Conferiríamos o caminho e o nome do arquivo de teste (`.test.js`), o script `"test"` no `package.json` e o log do runner para garantir que os casos de teste realmente foram encontrados e executados.

**Observação após a execução:** O log do Node.js exibe explicitamente a contagem de testes executados, aprovados e reprovados.

**Evidência:**
* **Caminho do arquivo de teste:** `tests/pontuacao.test.js`
* **Caminho do package.json:** `package.json`
* **Comando definido para os testes:** `npm test` (`"test": "node --test"`)

---

## Etapa 06 Primeiro workflow de integração contínua

### Q11

Preveja se o commit que cria esse YAML na main inicia o pipeline. Qual evento e qual filtro do arquivo justificam sua resposta?

**Resposta:** Sim, o commit que cria o arquivo `.github/workflows/ci-cd.yml` diretamente na branch `main` inicia o pipeline automaticamente, justificado pelo evento `on: push:` combinado com o filtro `branches: [main]`.

**Observação após a execução:** Confirmado; logo após o commit `Configura CI do quiz` na `main`, o workflow `CI do Quiz` iniciou automaticamente na aba Actions.

### Q12

Qual é a vantagem de registrar o workflow no mesmo histórico do código da aplicação?

**Resposta:** Cada alteração no pipeline fica versionada junto com o código da aplicação no mesmo histórico de commits, permitindo rastrear, auditar e reverter mudanças na automação e no código de forma sincronizada.

**Observação após a execução:** O arquivo `.github/workflows/ci-cd.yml` aparece no histórico da `main` ao lado dos arquivos da aplicação.

**Evidência:**
* **Caminho do YAML:** `.github/workflows/ci-cd.yml`
* **Identificador do commit que o criou:** `97730e4` (`Configura CI do quiz`)

---

## Etapa 07 Execução no Actions e leitura dos logs

### Q13

Por que configuramos a versão do Node.js no runner? No trecho, o que significam v7 e 24?

**Resposta:** Configuramos a versão do Node.js para garantir um ambiente padronizado e compatível com o projeto, evitando falhas causadas por atualizações ou diferenças na imagem padrão da máquina virtual. No trecho, `v7` indica a versão principal da action `actions/setup-node` e `24` define a versão principal do Node.js instalada no runner (`v24.22.3`).

**Observação após a execução:** O passo `Preparar Node.js` instalou e exibiu a versão `v24.22.3` antes de executar `npm test`.

### Q14

Que dados do log você registraria para comprovar que esta revisão foi verificada? Indique também a diferença entre uses e run.

**Resposta:** Registraria o identificador do commit (`2ad24f0`), a branch (`main`), o evento disparador (`push` ou `workflow_dispatch`), a versão do Node.js (`v24.22.3`) e o resumo dos testes (`tests 5, pass 5, fail 0`). A diferença é que `uses` executa uma action pronta (como `actions/checkout@v6`), enquanto `run` executa comandos diretamente no terminal do runner (como `npm test`).

**Observação após a execução:** Tanto a execução automática por `push` quanto a execução manual por `workflow_dispatch` concluíram com os 5 testes aprovados.

**Evidência:**
* **Execução automática (evento `push`):** https://github.com/Viickbr/quiz-devops-aula/actions/runs/46965308388/job/143764459652
* **Execução manual (evento `workflow_dispatch`):** https://github.com/Viickbr/quiz-devops-aula/actions/runs/46971473995
* **Resumo real dos testes:** `tests 5, pass 5, fail 0`

---

## Etapa 08 Falha controlada e correção

### Q15

Antes de executar, quais dos cinco casos você prevê que falharão ao dobrar o ponto por acerto? Justifique.

**Resposta:** Falham os dois casos com acertos: `uma resposta correta soma um ponto` (retorna `2` em vez de `1`) e `tres respostas corretas somam tres pontos` (retorna `6` em vez de `3`). Os outros três casos seguem passando porque não entram no `if` de acerto e continuam somando `0`.

**Observação após a execução:** A previsão se confirmou exatamente: `uma resposta correta soma um ponto` falhou com esperado `1` e recebido `2`, bloqueando a execução com status `Failure`.

### Q16

Por que reexecutar a execução defeituosa não substitui fazer o commit da correção? Use os identificadores das execuções na explicação.

**Resposta:** Reexecutar a run defeituosa (`#7`, commit `444d4e6`) roda o teste novamente sobre o mesmo commit que ainda contém o bug (`pontos += 2`), mantendo a falha. Já o commit de correção (`b4669e2`) cria uma nova revisão no histórico com `pontos += 1` e dispara uma nova execução (`#9`), validando que o código atual da `main` voltou a passar nos 5 testes.

**Observação após a execução:** O histórico registrou a falha no commit `444d4e6` e o retorno ao sucesso após restaurar `pontos += 1`.

**Evidência:**
* **Execução com erro:** https://github.com/Viickbr/quiz-devops-aula/actions/runs/46995131482 (commit `444d4e6` — `Demonstra falha na pontuacao`)
* **Teste reprovado:** `uma resposta correta soma um ponto` — **Esperado:** `1` | **Recebido:** `2`
* **Execução corrigida:** https://github.com/Viickbr/quiz-devops-aula/actions/runs/47000604037 (commit `b4669e2` — `Recupera fluxo de publicacao`)

---

## Etapa 09 Publicação condicionada e configuração do Pages

### Q17

O que needs: testes exige antes de permitir o job publicar neste workflow? Por que o nome usado é testes?

**Resposta:** `needs: testes` exige que o job `testes` seja concluído com sucesso (`success`) antes de o job `publicar` iniciar; se os testes falharem, a publicação é bloqueada. O nome `testes` é usado porque corresponde exatamente à chave/ID do job de testes definido em `jobs:` no workflow.

**Observação após a execução:** Na execução `#5` (commit `2efb735`), o job `Publicar site` aguardou a conclusão com sucesso de `Testar pontuacao` para iniciar o deploy.

### Q18

Como a publicação automática deste exercício caracteriza implantação contínua? Como seria uma liberação com decisão humana após os testes?

**Resposta:** Caracteriza implantação contínua porque, após o `push` na `main` passar nos testes, o site é publicado automaticamente no GitHub Pages sem intervenção manual. Com decisão humana, haveria uma aprovação manual obrigatória (como um `environment` com revisores no GitHub Actions) entre os testes e o deploy.

**Observação após a execução:** Com o GitHub Pages configurado para **GitHub Actions**, cada alteração aprovada na `main` passou a atualizar o site automaticamente.

**Evidência:**
* **Commit que alterou o workflow:** `2efb735` (`02_ci_cd_pages.yml`)
* **Linha que conecta os jobs:** `needs: testes`

---

## Etapa 10 Artefato publicado e mudança visível

### Q19

O que o path ./site seleciona para o artefato de publicação? Por que precisamos conferir esse caminho?

**Resposta:** O `path: './site'` seleciona apenas os arquivos estáticos da aplicação web (HTML, CSS e JS dentro da pasta `site`) para empacotar no artefato do GitHub Pages. Precisamos conferir esse caminho para não publicar arquivos internos do repositório (como `tests/` ou `package.json`) nem causar erro `404` por apontar para uma pasta sem `index.html`.

**Observação após a execução:** O artefato foi empacotado exclusivamente com o conteúdo de `./site` e publicado com sucesso no GitHub Pages.

### Q20

Que evidências ligam a alteração do título à versão que está no endereço publicado?

**Resposta:** O commit `Atualiza titulo publicado` (`a68c38e` / `326b56c`) na `main` com a alteração do `<h1>` em `site/index.html`, a execução do workflow `CI/CD do Quiz` associada a esse commit com os jobs `Testar pontuacao` e `Publicar site` aprovados, e o título `Quiz Cloud e DevOps versao 2` exibido no endereço publicado do GitHub Pages.

**Observação após a execução:** Ao abrir o site e testar manualmente, 3 acertos somaram 3 pontos, 0 acertos somaram 0 pontos, o botão Reiniciar funcionou e o novo título apareceu atualizado.

**Evidência:**
* **Endereço do site:** https://viickbr.github.io/quiz-devops-aula/
* **Commit do novo título:** `a68c38e` (`Atualiza titulo publicado`)
* **Link da execução que publicou a mudança:** https://github.com/Viickbr/quiz-devops-aula/actions/runs/46992623764

---

## Etapa 11 Bloqueio de uma versão com defeito

### Q21

A execução com falha retirou o site do ar? Explique o que você observou no endereço publicado e no job publicar.

**Resposta:** Não, a execução com falha não tirou o site do ar. No job `Publicar site`, o status ficou `skipped` porque `needs: testes` impediu o deploy após a falha de `Testar pontuacao`, mantendo no endereço publicado a versão estável anterior (onde 1 acerto continuou somando `1` ponto, enquanto o teste com defeito recebeu `2`).

**Observação após a execução:** O site permaneceu acessível e funcional durante a falha; após o commit `Recupera fluxo de publicacao`, o deploy voltou a ser executado normalmente.

### Q22

Como a mesma evidência demonstra integração contínua e controle da implantação? Identifique cada parte do processo.

**Resposta:** A integração contínua aparece na execução automática dos 5 testes a cada `push` na `main` (validando tanto a falha quanto a correção). O controle da implantação aparece no `needs: testes` no job `Publicar site`, que bloqueia a publicação (`skipped`) quando os testes falham — preservando a versão estável no ar — e só libera o deploy quando a suíte passa.

**Observação após a execução:** O histórico do Actions evidencia claramente o bloqueio (`skipped`) na execução `#7` e a liberação do deploy na execução `#9`.

**Evidência:**
* **Execução com testes reprovados e `publicar` `skipped`:** https://github.com/Viickbr/quiz-devops-aula/actions/runs/46995131482 (commit `444d4e6`)
* **Execução da recuperação com ambos aprovados:** https://github.com/Viickbr/quiz-devops-aula/actions/runs/47000604037 (commit `b4669e2`)

---

## Etapa 12 Novo teste e explicação individual do pipeline

### Q23

**Integrante:** Vitória Maria Brandão Machado (e equipe)

Se alguém remover needs: testes do job publicar, a falha de testes ainda garante o bloqueio? Qual configuração você restauraria e como comprovaria a correção?

**Resposta:** Não, sem `needs: testes` o deploy pode rodar mesmo com falha nos testes. Eu recolocaria `needs: testes` no job `publicar` e comprovaria testando uma falha (verificando `publicar` como `skipped`) e depois uma correção (com ambos os jobs aprovados).

**Observação após a execução:** Com `needs: testes` mantido e o sexto caso adicionado em `tests/pontuacao.test.js`, o pipeline executou os 6 testes (`tests 6, pass 6, fail 0`) e publicou a versão final.

### Q24

**Integrante:** Vitória Maria Brandão Machado (e equipe)

Escolha um comportamento de uma aplicação que seu grupo poderia construir. Proponha um teste com entrada e resultado esperado e explique em que momento do pipeline ele deve executar.

**Resposta:** Na busca de baterias por veículo, um teste com modelo válido deve retornar compatibilidade com amperagem e entrada vazia/inválida deve retornar lista vazia sem erro. Ele deve rodar na etapa de testes (CI) antes do deploy, a cada `push` ou `pull_request`.

**Observação após a execução:** A suíte finalizada comprova o funcionamento completo do fluxo de CI/CD desde o commit até a publicação protegida por testes.

**Evidência:**
* **Resultado previsto antes de editar (`[0, null, 2]` vs. `[0, 1, 2]`):** `2` pontos
* **Commit:** `648b664` (`Amplia verificacao de respostas em branco`)
* **Link da execução final com 6 testes:** https://github.com/Viickbr/quiz-devops-aula/actions/runs/47002153595
* **Resumo final:** `tests 6, pass 6, fail 0` | `Testar pontuacao` (`6s`) e `Publicar site` (`13s`) aprovados
* **Endereço publicado:** https://viickbr.github.io/quiz-devops-aula/