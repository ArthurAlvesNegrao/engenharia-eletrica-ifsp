# Sensor de Força

Mede a força de preensão da mão: a criança aperta uma alça ligada a uma célula de carga, e o valor aparece no display. É um apoio para os profissionais observarem força e coordenação motora, importantes para a Libras, sem caráter diagnóstico.

Módulo do projeto [SINAIS](../).

![Protótipo do Sensor de Força](../imagens/sensor-de-forca-prototipo.jpg)

## Componentes

| Componente | Função |
|---|---|
| ESP32 DevKit V1 (30 pinos) | Lê o HX711, controla o display e lê o botão de tara |
| Célula de carga 60 kgf + módulo HX711 (ADC 24 bits) | Mede a força na alça de pegada |
| LCD 16×2 com módulo I²C | Mostra a força medida (recorte de 8 × 3,6 cm na caixa) |
| Botão de tara | Zera a leitura antes de cada medição |
| L7805 + capacitor eletrolítico 100 µF | 12 V → 5 V para ESP32 e display |
| LED indicador com resistor 1 kΩ, bornes, conector P4 | Complementos |

## Placa

Face simples, 90 × 65 mm, com ESP32 e HX711 encaixados em barras de pinos fêmea.

![Layout da PCB](../imagens/sensor-de-forca-pcb.jpg)

---

Arthur Alves Negrão · [Portfólio](https://arthuralvesnegrao.github.io/portfolio-arthur/) · [LinkedIn](https://www.linkedin.com/in/arthur-alves-negr%C3%A3o-8ba538252/)
