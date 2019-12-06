# Sprint 2

## Período

**Início:** 26/11/2019 

**Fim:**    05/12/2019

## Integrantes
```
Hevelyn Sthefany Lima de Carvalho   | 17/0059031 
Igor Bispo de Moraes                | 17/0050432 
Giordano Süffert Monteiro           | 17/0011160  
Breno Augusto Fatureto de Bortolli   | 17/0007014  
Otho Teixeira Komatsu               | 17/0020142 
```

## Discussão

**ScrumMaster:** Hevelyn Sthefany Lima de Carvalho

**Project Owner:** Igor Bispo de Moraes

## Meta decidida numa reunião
Concluir 2 features de +2 pontos, 1 por dupla, na 2ª Sprint.

Após a familiarização dos membros com o Rails pela realização das features 8 e 9 na Sprint 1, realizar na Sprint 2 a conclusão das features 5 e 6, um pouco mais complexas que as anteriores, dado que os integrantes já possuem maior habilidade com a ferramenta. 


# Histórias de usuário

Issue|Histórias de usuário|Pontuação|Responsável(eis)|Situação
-----|--------------------|---------|----------------|--------
09   | Como um administrador, para que eu possa ter um controle da agenda do dia, eu gostaria de visualizar todas as reservas feitas para o dia atual | 2+ | Breno e Igor| Done - Sprint 1
08   | Como um administrador, para que não existam conflitos de horário nas reservas, eu gostaria de ver as solicitações que possuem conflito de horários e escolher qual será aprovada.| 2+ | Giordano e Hevelyn| Done - Sprint 1
07   | Como um usuário do sistema, para que eu possa solicitar uma nova reserva, eu gostaria de receber uma notificação caso uma reserva minha tenha sido cancelada | 2+ | | TODO
06   | Como um usuário autenticado, para que eu saiba se meu pedido foi aceito, eu gostaria de ver o status da minha solicitação | 2+ | Otho e Breno | Done - Sprint 2
05   | Como um usuário cadastrado, para que não existam conflitos nas reservas, eu gostaria de saber os horários disponíveis para uma sala.| 2+ | Giordano e Igor | Done - Sprint 2
04   | Como um administrador autenticado, para que eu possa reservar salas, eu gostaria de poder reservar salas sem precisar fazer uma solicitação.| 2+ |  | TODO
03   | Como um usuário cadastrado, para que eu tenha as permissões corretas dentro do sistema, eu gostaria de receber um email de confirmação do meu cadastro.| 2+ |  | TODO
02   | Como um usuário não autenticado, para que eu possa utilizar o sistema, eu gostaria de me cadastrar com meu e-mail institucional.| 2+ |  | TODO

## Histórias concluídas nesta Sprint

Issue|Histórias de usuário|Pontuação|Responsável(eis)|Situação
-----|--------------------|---------|----------------|--------
06   | Como um usuário autenticado, para que eu saiba se meu pedido foi aceito, eu gostaria de ver o status da minha solicitação | 2+ | Otho e Breno | Done
05   | Como um usuário cadastrado, para que não existam conflitos nas reservas, eu gostaria de saber os horários disponíveis para uma sala.| 2+ | Giordano e Igor | Done

## Pontos acumulados (Sprints 1 e 2)
#### 8 pontos.

## Dificuldades
#### Feature 6: Como um usuário autenticado, para que eu saiba se meu pedido foi aceito, eu gostaria de ver o status da minha solicitação:
- Integração de novos testes. O campo "status" não era considerado nos steps dos testes anteriores, logo o campo possuia valor 0 como default. No entanto, no novo teste criado, era verificado apenas status com valor 1,2 ou 3, gerando exceção caso contrário. Solução, definir valor default como 1.

#### Feature 5: Como um usuário cadastrado, para que não existam conflitos nas reservas, eu gostaria de saber os horários disponíveis para uma sala:
- Característica da linguagem ruby que, quando populadas todas as chaves de um hash com uma mesma variável array, se passado somente um array era criada somente uma cópia dessa variável e todas as chaves teriam como elemento a referência para ela, de forma que modificar o conteúdo de uma chave modificaria de todas as outras. Solução, popular com uma duplicação dessa variável.

## Metas para próxima Sprint(3)
Refatoração e documentação do código. Adequar o código aos seguintes pontos:
- Complexidade ciclomática < 10 por método
- ABC Score < 20 por método
- Cobertura dos testes (RSpec) > 90%
- Happy Path e Sad Path nas features do Cucumber
- Documetação do código com RDoc

