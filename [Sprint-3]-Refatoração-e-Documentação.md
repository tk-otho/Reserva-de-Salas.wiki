# Sprint 3

## Período

**Início:** 06/12/2019 

**Fim:**    12/12/2019

## Integrantes
```
Hevelyn Sthefany Lima de Carvalho   | 17/0059031 
Igor Bispo de Moraes                | 17/0050432 
Giordano Süffert Monteiro           | 17/0011160  
Breno Augusto Fatureto de Bortolli  | 17/0007014  
Otho Teixeira Komatsu               | 17/0020142 
```

## Discussão

**ScrumMaster:** Giordano Süffert Monteiro

## Meta
Refatoração e documentação do código. Adequar o código aos seguintes pontos:
- Complexidade ciclomática < 10 por método
- ABC Score < 20 por método
- Cobertura dos testes (RSpec) > 90%
- Happy Path e Sad Path nas features do Cucumber
- Documetação do código com RDoc

Aprendizado dos membros do grupo sobre a utilização de ferramentas de análise do código de forma a refatorá-lo para que não existam métodos complexos demais, exista uma cobertura e variedade de testes suficientes, e exista uma documentação clara sobre os métodos e funcionalidades implementadas no decorrer das duas sprints anteriores.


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

## Modificações desta Sprint

### Saikuro (Complexidade ciclomática < 10)
Método|Complexidade ciclomática antiga|Complexidade ciclomática nova
-----|--------------------|-------------------
Nenhum|------|------

**File path:** /saikuro 

### Rubycritic (ABC Score < 20)
Método|ABC Score Antigo|ABC Score Novo
-----|------|-------
rooms_available_controller#show|32|19

**File path:** /tmp/rubycritic 

### SimpleCov (Cobertura dos testes RSpec > 90%)
Cobertura total antiga|Cobertura total nova
-----|--------------------
95.39%|95.39%

### RDoc
Arquivos documentados (inclui todos os métodos nele presentes)
|---|
appointments_controller.rb
today_appointments_controller.rb
rooms_available_controller.rb
rooms_helper.rb
today_appointments_helper.rb
rooms_available_helper.rb
README.rdoc

**File path:** /doc

## Pontos acumulados (Sprints 1 e 2)
#### 8 pontos.

## Dificuldades

* Correção de teste rspec errôneos da sprint passada e correção de elementos utilizados por outros testes já realizados que haviam sido alterados durante a sprint2, o que gerou mais trabalho do que a refatoração do código esperada para essa etapa.