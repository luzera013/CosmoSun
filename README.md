# CosmoSun
COSMOSUN ☀️
Descrição do Projeto

O CosmoSun é uma plataforma desenvolvida para auxiliar usuários na análise da viabilidade da instalação de sistemas fotovoltaicos (energia solar) em residências.

A solução utiliza dados de irradiação solar obtidos através da NASA POWER API para estimar o potencial de geração de energia, economia financeira e tempo de retorno do investimento.

Além da plataforma web, o projeto possui uma simulação em Arduino representando conceitos de Edge Computing, utilizando um sensor de luminosidade para indicar níveis de incidência solar.

Objetivo da Solução

Desenvolver uma ferramenta capaz de:

Avaliar a viabilidade da instalação de painéis solares.
Estimar economia mensal e anual.
Calcular o tempo de retorno do investimento (Payback).
Demonstrar conceitos de Edge Computing utilizando Arduino.
Tecnologias Utilizadas
Plataforma Web
HTML5
CSS3
JavaScript
NASA POWER API
Hardware
Arduino Mega
Sensor de Luminosidade (LDR Module)
3 LEDs (Verde, Amarelo e Vermelho)
Resistores 220Ω
Protoboard
Fios de conexão
Funcionamento do Sistema

A plataforma consulta dados de irradiação solar da NASA POWER API e realiza cálculos para estimar:

Potencial de geração solar.
Economia de energia.
Economia financeira.
Tempo de retorno do investimento.

O circuito Arduino simula uma estação local de monitoramento:

LED Verde → Alta incidência solar.
LED Amarelo → Média incidência solar.
LED Vermelho → Baixa incidência solar.
Estrutura do Circuito
Sensor de Luminosidade
Sensor	Arduino
VCC	5V
GND	GND
AO	A0
LEDs
LED	Pino Arduino
Verde	8
Amarelo	9
Vermelho	10

Todos os LEDs utilizam resistores de 220Ω e estão conectados ao GND.

Instruções de Execução
Plataforma Web
Baixar os arquivos do projeto.
Abrir o arquivo index.html.
Utilizar a interface para visualizar os indicadores solares.
Simulação Arduino
Abrir o projeto no Wokwi.
Iniciar a simulação.
Alterar o nível de luminosidade do sensor.
Observar a mudança dos LEDs.
Estrutura do Repositório
COSMOSUN/

├── index.html
├── style.css
├── script.js
├── arduino/
│   └── cosmosun.ino
├── imagens/
├── README.md
Integrantes

Felipe Santos Ribas - RM569121 
Orion Cavalcante França - RM573677 
Luiz Gonzaga Lima de Cerqueira- RM572446 

Links
GitHub

https://github.com/luzera013/CosmoSun.git

Simulação Wokwi

https://wokwi.com/projects/466316404034599937


Funcionamento da plataforma CosmoSun.
Consulta de dados solares.
Cálculo de viabilidade.
Funcionamento do circuito Arduino.
Aplicação dos conceitos de Edge Computing.