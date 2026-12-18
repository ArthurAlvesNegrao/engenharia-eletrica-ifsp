# Monitor de Libras

Painel com 36 botões de letras e números (0 a 9 e A a Z). Ao apertar um botão, o display mostra um vídeo curto com o sinal correspondente no alfabeto manual da Libras (datilologia).

Módulo do projeto [SINAIS](../).

![Monitor de Libras montado](../imagens/monitor-de-libras-montado.jpg)

## Componentes

| Componente | Função |
|---|---|
| ESP32 DevKit (30 pinos) | Lê o teclado, acessa o cartão SD e controla o display |
| TCA8418 | Varredura do teclado por I²C, matriz 4 × 10, avisa o ESP32 por interrupção |
| 37 botões pulsadores | Furos de 1,8 cm no painel |
| Display TFT 3,5" (SPI, sem toque) | Mostra os vídeos (recorte de 9,5 × 5,8 cm) |
| Leitor de cartão SD (mesmo SPI do display) | Guarda os vídeos em MJPEG |
| LM2596 + diodo Schottky 1N5819 | 12 V → 5 V, com proteção contra retorno de corrente |
| Pull-ups 10 kΩ e 4,7 kΩ, capacitor de desacoplamento | Complementos |

## Placa

Placa perfurada de 56 × 33 furos (≈ 14,2 × 8,4 cm).

![Esquema da placa perfurada](../imagens/monitor-de-libras-placa-perfurada.jpg)
![Circuito montado](../imagens/monitor-de-libras-circuito.jpg)
![Painel com legendas](../imagens/monitor-de-libras-legendas.jpg)

---

Arthur Alves Negrão · [Portfólio](https://arthuralvesnegrao.github.io/portfolio-arthur/) · [LinkedIn](https://www.linkedin.com/in/arthur-alves-negr%C3%A3o-8ba538252/)
