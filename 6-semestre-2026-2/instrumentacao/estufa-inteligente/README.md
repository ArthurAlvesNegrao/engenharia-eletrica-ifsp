# Estufa Inteligente: monitoramento e controle do microclima com ESP32

Estufa fechada de bancada que mede temperatura e umidade relativa e aciona automaticamente ventilação, nebulização e iluminação. Trabalho da disciplina de Instrumentação do Bacharelado em Engenharia Elétrica, IFSP Câmpus Campinas, exposto na IV Mostra de Projetos do câmpus.

**Equipe:** Arthur Alves Negrão, Diogo Puccette e Pedro Pineda
**Orientação:** Prof. Felipe Marques Pires e Prof. Francisco Ubaldo Vieira Junior

**Minha parte:** estrutura, instrumentação, placa de controle, calibração e ensaios. A estratégia de controle (PID-Fuzzy) foi desenvolvida por outro integrante.

![Esquema da estufa](imagens/esquema-estufa.jpg)

## Por que

Em uma estufa pequena e fechada, temperatura e umidade são acopladas: ventilar para resfriar também seca o ar, e nebulizar para umedecer também esfria. Ajustar uma variável de cada vez, sem medir, raramente chega a um ponto estável. A proposta foi medir o microclima com sensores de boa exatidão e acionar os atuadores por um microcontrolador.

## Visão geral

![Diagrama de blocos](imagens/diagrama-de-blocos.jpg)

| Parte | Escolha |
|---|---|
| Controlador | ESP32 (preferido ao Raspberry Pi por ter PWM, I²C e SPI em hardware e custar menos) |
| Temperatura | PT100 lido por MAX31865 via SPI (R_REF = 430 Ω, resolução ≈ 0,03 °C) |
| Temperatura e umidade | SHT30 via I²C (±2 %UR e ±0,2 °C típicos) |
| Atuadores (12 V) | 2 ventiladores, bomba RS-385 com bicos nebulizadores, fita LED 5050 6500 K (24 W) |
| Estrutura | Compensado naval 10 mm, 90 × 52 × 35 cm (≈ 145 L internos), forrado com Mylar |
| Cultivo | Bandeja de 30 L sem furos, drenada por argila expandida e manta Bidim |

## Estrutura

| Painel | Quantidade | Dimensões (cm) |
|---|---|---|
| Base e tampa | 2 | 90 × 52 |
| Fundo e porta frontal | 2 | 90 × 33 |
| Laterais | 2 | 50 × 33 |

Laterais, fundo e porta ficam entre base e tampa. Peças unidas com parafusos 3,5 × 30 mm; porta com duas dobradiças e puxador. Acabamento em verniz acetinado e tinta PVA preta, interior com lona Mylar para refletir a luz de volta às plantas.

**Ventilação:** como em um gabinete de computador. O ar entra a meia altura em uma lateral e sai por um cooler de 100 mm na lateral oposta, cerca de 6 cm acima do centro, ligado a um duto aluminizado. Furos de ≈ 9 cm.

**Irrigação:** nebulização, que umedece o ar e rega ao mesmo tempo. A bomba funciona em pulsos curtos com limite de tempo no firmware, porque a bandeja não drena.

## Placa de controle

![Placa de controle](imagens/placa-de-controle.jpg)

- KiCad, face simples, só componentes PTH, 128 × 120 mm, fabricada na prototipadora do câmpus
- ESP32 encaixado em barra de pinos fêmea (troca sem dessoldar)
- 3 canais de potência (ventiladores, bomba, fita LED): MOSFET de nível lógico, resistor de gate 220 Ω e 10 kΩ gate-terra
- Diodos Schottky 1N5819 de roda livre nas cargas indutivas
- Entrada 12 V de fonte de 5 A com fusível de 4 A; LM2596 externo ajustado para 5,3 V alimentando o ESP32 por diodo
- Bornes para SHT30 (pull-up 4,7 kΩ), MAX31865 e DS3231 opcional
- Trilhas: 3 mm no +12 V e LED, 2 mm na bomba e ventiladores, 1,5 mm no 5 V e terra, 0,8 mm nos sinais
- Verificação de regras do KiCad sem erros

| Função | GPIO | Função | GPIO |
|---|---|---|---|
| PWM bomba | 5 | I²C SDA | 8 |
| PWM ventiladores | 6 | I²C SCL | 9 |
| PWM fita LED | 7 | SPI CS | 10 |
| SPI MOSI | 11 | SPI SCK | 12 |
| SPI MISO | 13 | | |

Pinagem para ESP32-S3-DevKitC-1. Corrente prevista em 12 V: ≈ 3,3 A (LED 2,0 A, bomba 0,83 A, ventiladores 0,28 A, resto ESP32 e sensores).

[Esquemático completo](imagens/esquematico-placa.jpg)

## Calibração

**PT100:** comparado a um termômetro infravermelho em água gelada, 10 leituras simultâneas, incerteza calculada pelo ISO GUM. A incerteza expandida ficou em ≈ 2,5 °C, alta para a aplicação, porque o termômetro IR mede só a superfície da água, o meio não era agitado nem termostatizado e o PT100 estava ligado a 2 fios.

**SHT30 (umidade):** método do pote hermético com solução saturada de NaCl (75,29 ± 0,12 %UR a 25 °C). Média de 73,84 %UR, incerteza expandida de 0,95 %UR, abaixo da tolerância do sensor. O desvio médio de 1,41 %UR pode ser corrigido por offset no firmware.

## Ensaios

| Atuador | Resultado |
|---|---|
| Ventilação (100 % PWM) | UR caiu ≈ 13,8 pontos e T ≈ 0,3 °C; 95 % da queda em 4,3 min |
| Nebulização (pulsos de 5 s a cada 5 min) | Cada pulso eleva a UR; a evaporação baixa um pouco a temperatura |
| Iluminação (50 % PWM) | T subiu ≈ 1,2 °C em 50 min, ainda sem estabilizar; UR ficou entre 94 e 98 % |

## Lista de materiais e custos

Valores pagos segundo notas fiscais. Não inclui o que a equipe já tinha (ESP32, fonte, bomba).

| Item | Categoria | Qtd. | Unitário | Total |
|---|---|---|---|---|
| Compensado naval 10 mm cortado sob medida | Estrutura | 1 | R$ 200,00 | R$ 200,00 |
| Dobradiça 3 1/2" | Fixação | 2 | R$ 6,00 | R$ 12,00 |
| Verniz acetinado incolor 225 ml | Estrutura | 1 | R$ 29,50 | R$ 29,50 |
| Trincha 3/4" | Ferramentas | 1 | R$ 5,00 | R$ 5,00 |
| Trincha 2" | Ferramentas | 1 | R$ 13,00 | R$ 13,00 |
| Kit 4 lonas refletivas Mylar 2,10 × 1,40 m | Cobertura | 1 | R$ 59,90 | R$ 59,90 |
| Duto aluminizado flexível 100 mm (1 m) | Ventilação | 1 | R$ 14,96 | R$ 14,96 |
| Bandeja retangular 30 L | Estrutura | 1 | R$ 64,63 | R$ 64,63 |
| Sensor PT100 encapsulado | Instrumentação | 1 | R$ 33,90 | R$ 33,90 |
| Sensor SHT30 I²C à prova d'água | Instrumentação | 1 | R$ 63,80 | R$ 63,80 |
| Barra de pinos fêmea 1 × 20 (20 pç) | Eletrônica | 1 | R$ 19,71 | R$ 19,71 |
| Parafuso para madeira 3,5 × 30 mm (100 un) | Fixação | 1 | R$ 11,75 | R$ 11,75 |
| MOSFET IRFZ44N (5 un) | Eletrônica | 1 | R$ 27,16 | R$ 27,16 |
| Puxador tipo alça 140 mm (2 un) | Fixação | 1 | R$ 28,68 | R$ 28,68 |
| Manta geotêxtil Bidim 1 × 1 m | Irrigação e drenagem | 1 | R$ 19,00 | R$ 19,00 |
| Kit argila expandida + manta 4 L | Irrigação e drenagem | 1 | R$ 26,79 | R$ 26,79 |
| Bico nebulizador para microtubo 4 mm (10 un) | Irrigação e drenagem | 1 | R$ 21,85 | R$ 21,85 |
| Tinta PVA fosca preta 500 ml | Estrutura | 1 | R$ 41,90 | R$ 41,90 |
| Tubo de poliuretano 10 × 7 mm | Irrigação e drenagem | 5 m | R$ 8,00 | R$ 40,00 |
| **Total** | | | | **R$ 733,53** |

## Para quem for replicar

- Ligue o PT100 a 3 fios: cancela a resistência dos condutores sem depender de calibração
- Calibre com ponto de gelo e ponto quente, e meça com multímetro o resistor de referência real do módulo MAX31865
- Use um MOSFET de nível lógico de verdade (IRLZ44N). O IRFZ44N, usado na montagem, tem limiar de 2 a 4 V e pode não conduzir plenamente com 3,3 V
- Posicione os sensores na altura das folhas, longe da fita LED, dos bicos e da placa

---

Arthur Alves Negrão · [Portfólio](https://arthuralvesnegrao.github.io/portfolio-arthur/) · [LinkedIn](https://www.linkedin.com/in/arthur-alves-negr%C3%A3o-8ba538252/)
