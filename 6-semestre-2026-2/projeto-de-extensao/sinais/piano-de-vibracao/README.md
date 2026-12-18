# Piano de Vibração

Um transdutor tátil vibra a superfície da caixa na frequência das notas musicais. Um botão troca a nota em sequência (dó, ré, mi, fá, sol, lá, si e volta), para a criança sentir cada vibração separadamente. Feito para a sala sensorial da ACESA, aproveitando a maior sensibilidade tátil de pessoas com surdez congênita.

Começou como um piano de areia (cimática), que não deu o resultado esperado e foi substituído.

Módulo do projeto [SINAIS](../).

![Piano de Vibração](../imagens/piano-de-vibracao-prototipo.jpg)

## Componentes

| Componente | Função |
|---|---|
| ESP32 | Gera o áudio digital de cada nota |
| DAC PCM5102A (I²S) | Converte o áudio para analógico |
| Amplificador classe D TPA3116 (12 V) | Dá potência para o transdutor |
| Transdutor tátil de vibração | Acoplado à face superior da caixa |
| Botão de seleção de nota | Avança para a próxima nota |
| LM2596 | 12 V → 5 V para o ESP32 |

---

Arthur Alves Negrão · [Portfólio](https://arthuralvesnegrao.github.io/portfolio-arthur/) · [LinkedIn](https://www.linkedin.com/in/arthur-alves-negr%C3%A3o-8ba538252/)
