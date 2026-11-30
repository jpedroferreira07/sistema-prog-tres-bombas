# Sistema Programável de 3 Bombas

Trabalho de **Arquitetura de Computadores (AP1)** do Ibmec Barra da Tijuca, feito em grupo, que vale 30% da primeira nota. É um sistema programável que controla três bombas pelo nível de três reservatórios, com display, LEDs e alarme, montado num **Arduino Mega 2560** e protegido por uma caixa impressa em 3D.

O objetivo foi praticar eletrônica, programação de microcontrolador e montagem física simulando o controle de bombas.

- Explicação completa do trabalho, feita pelo professor: https://claytonjasilva.github.io/arq_aulas/trabalho_ap1_tres_bombas.html
- Página do projeto no meu portfólio: https://jpedroferreira07.github.io/portfolio/

## Minha participação

Ajudei em todas as partes do projeto, trabalhando em grupo: na montagem da placa, na programação e no projeto da caixa impressa em 3D.

## Como funciona

1. Três potenciômetros simulam o nível de três reservatórios, de 0 a 100%.
2. O Arduino Mega lê cada nível e decide sobre a bomba daquele reservatório, representada por um LED.
3. A bomba liga abaixo de 30%, desliga acima de 80% e mantém o estado entre os dois valores (histerese), o que evita liga e desliga rápido.
4. O display de 7 segmentos mostra a faixa de nível, de 1 a 9: quanto maior o nível, maior o dígito.
5. O alarme preventivo acende um LED quando o nível está perto do limite, e o alarme corretivo toca o buzzer quando passa dele.
6. Tudo fica numa caixa impressa em 3D, com os LEDs visíveis e o Mega preso de cabeça para baixo sob a tampa.

## Ferramentas

| Área | Itens |
| --- | --- |
| Microcontrolador | Arduino Mega 2560, programado em C/C++ |
| Componentes | 3 potenciômetros, LEDs e resistores, display de 7 segmentos D5611, buzzer e jumpers |
| Impressão 3D | Ultimaker 3, PLA, camada de 0,2 mm, sem suportes, 14 parafusos M3 |

## A caixa

Caixa de PLA de 165 × 112 × 55 mm, projetada para imprimir sem suportes, com os LEDs visíveis e os controles por fora. A montagem tem 6 passos: base, placa nos pilares, tampa, Arduino Mega sob a tampa, jumpers e fechamento.

![Caixa do sistema em vista explodida](imagens/1.png)

![Diagrama de ligação no protoboard](imagens/4.png)

![Display mostrando a faixa 6 e os três reservatórios](imagens/2.png)

![Caixa pronta](imagens/3.png)

![Passo 2 da montagem: placa nos pilares](imagens/5.png)

![Passo 5 da montagem: jumpers do protoboard aos pinos do Mega](imagens/6.png)

![Funcionamento: a bomba 2 liga com o reservatório abaixo de 30%](imagens/7.png)

Guia animado da montagem em 7 passos: [imagens/guia-montagem.mp4](imagens/guia-montagem.mp4)

## Desafio

Fazer tudo caber e funcionar numa caixa só: soldar a placa com LEDs e resistores, ligar potenciômetros, display e buzzer ao Mega e projetar uma caixa que imprimisse sem suporte, com os LEDs visíveis e o Arduino preso de cabeça para baixo sob a tampa.
