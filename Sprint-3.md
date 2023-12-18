IDE-EXPERIMENTADOR-GRUPO 1
Objetivo do Projeto:
Um fork no projeto principal contendo a implementação das features cujos cenários foram especificados na Sprint 1 e os respectivos testes em RSpec. Arquivo Markdown (Wiki) e o kanban do Zenhub do projeto atualizada com a documentação das issues e suas respectivas features implementadas.

Integrantes

202042720 - Aluizio Oliveira Gonçalves Filho

212008544 - Dyesi Fernanda Montagner de Sousa

190125586 - Fernando de Alcantara Barreto

202063669 - Ivanov Machado dos Santos

200022466 - Leticia Xavier de Oliveira

Scrum master: Fernando de Alcantara Barreto

Product Owner: Dyesi Fernanda Montagner de Sousa

Quem ficou responsável por cada funcionalidade?
Nesta sprint, os membros da equipe colaboraram de maneira unificada, unindo esforços para alcançar os objetivos estabelecidos. Por meio da ferramenta Discord todo o trabalho foi feito em sessões com pelo menos dois membros da equipe para cada função. As issues 4 e 5 foram desenvolvidas e as atividades principais nessa sprint foram, refatorações dos componentes em React, as controllers em Ruby e melhorias nos testes BDD unitários.

Quais funcionalidades serão desenvolvidas? Quais serão as regras de negócio para cada funcionalidade?
Criar um experimento com base em planos locais.
Classificar experimentos com uma tag.

## O foco nessa sprint é refatoração e documentação do código.

### SETUP
Para fazer tudo o que é proposto nesta sprint é necessário fazer o seguinte setup:

**ENTRAR NA BRANCH sprint3**

Entre no diretório do projeto.

Instale o rubycritic:
`gem install rubycritic`

Execute:
`bundle`

De permissão de execução para os arquivos no diretório `bin/`:
`chmod -R +x bin/`

`bundle install`

`bun install`

`rails db:migrate`

`bin/dev` (**deve inicializar pelo menos uma vez antes de rodar o cucumber**)

`rubycritic`

`rdoc`

`bundle exec rspec`

`bundle exec cucumber` também rodar `chromedriver --allowed-ips`

## /experiment/create
<img src="https://github.com/aluizi0/ide-experimentador/assets/45339608/6a3fae5f-41d2-4d91-8e24-a44edcb5675a" width="auto" height="350"/>

<img src="https://github.com/aluizi0/ide-experimentador/assets/45339608/02c11b1a-54f6-4d79-8cca-0599f88e35a0" width="auto" height="350"/>

## /experiment/classification
![image](https://github.com/aluizi0/ide-experimentador/assets/45339608/d87a14a8-8bd6-4b30-ba12-7278f5704bca)
![image](https://github.com/aluizi0/ide-experimentador/assets/45339608/06ba3c8c-f9e6-4780-9e94-89f7e939654e)

## RUBYCRITIC- ABC Score < 20 por método - complexidade por método menor que 20 (9.9) 
experiment_controller.rb é o arquivo que contém as principais alterações do backend.

<img src="https://github.com/aluizi0/ide-experimentador/assets/45339608/8a9caab4-73e8-41cd-9ae6-54a0c90be018" width="auto" height="400"/>

## Cucumber - Happy Path e Sad Path nas features do Cucumber

![cucumber](https://github.com/aluizi0/ide-experimentador/assets/45339608/6afe2e33-6738-4319-ac6b-aec664e65bdf)

## COVERAGE - Cobertura dos testes (RSpec) > 90% (96%)
experiment_controller.rb é o arquivo que contém as principais alterações do backend.

<img src="https://github.com/aluizi0/ide-experimentador/assets/45339608/bdd05cef-2130-43e0-9a69-30a8727d2143" width="auto" height="500"/>
<img src="https://github.com/aluizi0/ide-experimentador/assets/45339608/70c25c2f-c3c2-4a9d-9d0a-539da645f01f" width="auto" height="500"/>

## Documetação do código com RDoc - feito apenas na rota alterado por nós ExperimentController
<img src="https://github.com/aluizi0/ide-experimentador/assets/45339608/eed3d538-fe86-410a-85a7-0e86e5535500" width="auto" height="500"/>

Complexidade ciclomática < 10 por método não foi feito pois opacote indicado não está rodando na versão 2.7.5.
- https://github.com/metricfu/Saikuro