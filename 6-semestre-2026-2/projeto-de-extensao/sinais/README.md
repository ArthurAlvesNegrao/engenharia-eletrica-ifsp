# SINAIS – Sistema Interativo na Acessibilidade e Inclusão de Surdos

Painel interativo para crianças surdas atendidas pela **ACESA Capuava** (Valinhos, SP), feito como projeto de extensão do Bacharelado em Engenharia Elétrica do IFSP Câmpus Campinas. São quatro módulos independentes, cada um controlado por um ESP32, que estimulam habilidades motoras, cognitivas e de comunicação necessárias para aprender e usar a Libras.

**Equipe:** Arthur Alves Negrão, Henrique Romanetto dos Santos, Hugo Victor de Jesus Santos, João Gustavo Marquardt, Paola Camargo Bitteli, Pedro Pineda Rodriguez e Thiago Ferreira Monteiro Lobato
**Orientação:** Prof. Me. Diego Deotti

**Minha parte:** o [Jogo das Cores](jogo-das-cores/), da placa à montagem, as placas no KiCad do Sensor de Força e do piano, e a planilha de custos do grupo.

![Módulos na IV Mostra de Projetos](imagens/mostra-de-projetos-bancada.jpg)

## Os quatro módulos

| Módulo | O que faz | Eletrônica principal |
|---|---|---|
| [Jogo das Cores](jogo-das-cores/) | Jogo da memória com 4 botões iluminados | ESP32, botões arcade 60 mm com LED 12 V, transistores, buzzer, L7805 |
| [Sensor de Força](sensor-de-forca/) | Mede a força de preensão da mão | ESP32, célula de carga 60 kgf, HX711, LCD 16×2 I²C, L7805 |
| [Monitor de Libras](monitor-de-libras/) | Mostra em vídeo o sinal de cada letra ou número | ESP32, TCA8418, 37 botões, TFT 3,5", cartão SD, LM2596 |
| [Piano de Vibração](piano-de-vibracao/) | Vibra nas notas dó a si para sentir pelo tato | ESP32, DAC PCM5102A (I²S), TPA3116, transdutor tátil, LM2596 |

Todos os módulos usam fonte externa de 12 V com conector P4 e ficam em caixas de MDF com o nome da atividade gravado na tampa.

## Como o projeto foi feito

![Fluxograma](imagens/fluxograma.jpg)

1. Definição do escopo e visita ao parceiro para levantar as necessidades reais das crianças
2. Diagramas de blocos e desenho técnico do painel (quatro quadrantes em uma estrutura de 60 × 60 cm)
3. Seleção de componentes, placas e programação de cada módulo
4. Montagem no laboratório do câmpus: caixas de MDF com encaixes, peças metálicas cortadas na oficina
5. Testes e refinamentos
6. Exposição na IV Mostra de Projetos (17 e 18 de novembro de 2026)
7. Entrega à ACESA Capuava em 8 de dezembro de 2026, com avaliação de usabilidade e adequação pedagógica pelos profissionais da instituição

![Diagrama de blocos nível 0](imagens/diagrama-blocos-nivel-0.jpg)
![Diagrama de blocos nível 1](imagens/diagrama-blocos-nivel-1.jpg)
![Desenho técnico do painel](imagens/desenho-tecnico-painel.jpg)

Durante o projeto os módulos viraram caixas independentes, mais fáceis de montar, testar e transportar, e o piano de areia (cimática) foi trocado pelo Piano de Vibração, pensado para a sala sensorial da instituição.

## Resultado

A avaliação com os profissionais das áreas motora, linguística, pedagógica e de psicologia da ACESA foi positiva. Todos os módulos serão integrados às atividades da instituição, e a equipe de lá viu potencial de uso também com crianças com TEA.

## Custos

Veja [custos.md](custos.md): planilha de compras do grupo, por módulo.

---

Arthur Alves Negrão · [Portfólio](https://arthuralvesnegrao.github.io/portfolio-arthur/) · [LinkedIn](https://www.linkedin.com/in/arthur-alves-negr%C3%A3o-8ba538252/)
