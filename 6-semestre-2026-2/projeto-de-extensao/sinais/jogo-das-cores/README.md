# Jogo das Cores

Jogo da memória com quatro botões arcade iluminados (verde, vermelho, amarelo e azul). No início da partida os botões piscam em uma sequência aleatória, e a criança precisa apertar na mesma ordem, rápido. O canal visual é a via principal de estímulo, o que favorece concentração, reflexo e processamento de informação para crianças surdas, inclusive as com outras deficiências associadas.

Módulo do projeto [SINAIS](../), que eu desenvolvi.

![Protótipo do Jogo das Cores](../imagens/jogo-das-cores-prototipo.jpg)

## Lista de componentes

| Componente | Qtd. | Função |
|---|---|---|
| ESP32 DevKit V1 (30 pinos) | 1 | Gera as sequências, aciona os LEDs, lê os botões e toca o som |
| Botão arcade 60 mm com LED 12 V (verde, vermelho, amarelo, azul) | 4 | Estímulo luminoso e entrada da resposta |
| Transistor BC548 | 4 | Chave low-side dos LEDs de 12 V a partir dos 3,3 V do ESP32 |
| Resistor 220 Ω | 4 | Em série entre o pino do ESP32 e o transistor |
| Resistor 10 kΩ | 4 | Pull-down: mantém os LEDs apagados na inicialização |
| Buzzer piezoelétrico passivo 12 mm | 1 | Sons do jogo, ligado direto a um pino do ESP32 |
| Regulador L7805 + capacitor 220 nF | 1 | 12 V → 5 V para o ESP32 |
| Bornes de 2 vias | vários | Entrada de 12 V, saídas dos LEDs e entradas dos botões |
| Fonte 12 V com conector P4 | 1 | Alimentação |
| Caixa de MDF com tampa gravada | 1 | Estrutura |

## Circuito

- **Botões:** entradas com o pull-up interno do ESP32; o botão fecha o contato para o GND
- **LEDs dos botões:** acionados em low-side. O projeto previa MOSFETs IRLZ44N; na montagem foram usados BC548 nas mesmas posições, suficientes para a corrente dos LEDs (até 100 mA por canal)
- **Alimentação:** 12 V para os LEDs; o L7805 alimenta só o ESP32

## Placa

Placa de circuito impresso de face simples, 80 × 128 mm, só componentes PTH, desenhada no KiCad e fresada na prototipadora do IFSP Câmpus Campinas.

![Disposição dos componentes](../imagens/jogo-das-cores-placa.jpg)

## Como montar

1. Fabrique a placa (face simples, 80 × 128 mm) e solde os componentes PTH
2. Encaixe o ESP32 e ligue os quatro botões arcade pelos bornes: contato do botão para a entrada, LED para a saída do transistor
3. Faça os furos de 6 cm na tampa da caixa para os botões
4. Ligue a fonte de 12 V pelo conector P4
5. Grave o firmware no ESP32

## Custo

R$ 113,79 no planejamento do grupo (botões, placa ESP32 e jumpers). Veja [custos.md](../custos.md).

## O que ainda falta subir aqui

- [ ] Código do firmware
- [ ] Projeto do KiCad e Gerbers

---

Arthur Alves Negrão · [Portfólio](https://arthuralvesnegrao.github.io/portfolio-arthur/) · [LinkedIn](https://www.linkedin.com/in/arthur-alves-negr%C3%A3o-8ba538252/)
