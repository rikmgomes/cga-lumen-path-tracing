# cga-lumen-path-tracing

# Estudo Comparativo de Renderização: Lumen vs. Path Tracing na Unreal Engine 5.7.4
Este repositório contém os resultados e a documentação de um trabalho prático de renderização avançada, focado na comparação entre técnicas de iluminação global em tempo real (Lumen) e simulação fisicamente correta (Path Tracing). O principal objetivo deste estudo é evidenciar o *trade-off* entre performance e precisão física. Através de uma cena, o projeto analisa onde os algoritmos de aproximação em tempo real falham ou simplificam cálculos por questões de performance, e onde os métodos se destacam.

## 🎓 Contexto Acadêmico
* **Curso:** Jogos Digitais
* **Disciplina:** Computação Gráfica Avançada (2026/1)
* **Professor:** Guilherme Chagas Kurtz

## 🛠️ O Que Foi Feito e Como
Foi recriada uma **Cornell Box** clássica na Unreal Engine 5.7.4 por meio de objetos genéricos (cubos e esferas) e materiais customizados via propriedades.

**Construção da Cena:**
* **Iluminação Direta:** Utilização de fontes de luz de área (`RectLight`) para analisar a projeção de sombras (duras e suaves).
* **Transmissão e Refração (Vidro):** Inserção de uma esfera translúcida para testar a geração de fenômenos complexos, como cáusticas.
* **Reflexão Especular (Metal):** Uma esfera polida para validar o comportamento dos rebatimentos de raios no ambiente (reflexos perfeitos vs. limitações de *Surface Cache* do Lumen).
* **Iluminação Indireta (Global Illumination):** Paredes adjacentes em cores saturadas (vermelho e verde) para forçar o fenômeno de *Color Bleeding* sobre superfícies puramente brancas.

**Metodologia de Renderização:**
A cena foi submetida a duas pipelines de renderização distintas dentro da mesma engine:
1.  **Tempo Real (Lumen):** Renderização focada em interatividade (60 FPS), utilizando a solução dinâmica e híbrida da UE5. Para extrair o limite estético da ferramenta, a amostragem de tela (*Screen Percentage*) foi escalonada via console (200%).
2.  **Path Tracing:** Não houveram alterações através de um *Post Process Volume*, valores de *Max Bounces* e Amostras por Pixel (*Samples Per Pixel - SPP*) foram mantidos conforme pré-configurado.

## 📊 Principais Diferenças Observadas
* **Cálculo de Translucidez:** É o ponto de maior distanciamento. O Path Tracing calcula perfeitamente a luz atravessando o vidro duplo e concentrando-se em cáusticas no chão. O Lumen simplifica a refração, gerando artefatos e perdendo o volume da esfera.
* **Contato de Sombras e Oclusão:** As penumbras no Path Tracing são resolvidas de acordo com a área da luz e a distância dos objetos. No Lumen, nota-se o limite de suavidade ditado pelos mapas de sombra virtuais.
* **Estabilidade da Iluminação Indireta:** O *Color Bleeding* no Path Tracer é contínuo e exato. O tempo real apresenta boa aproximação geral, mas falha em reflexos e sombras muito finas dependentes de rebatimentos complexos ou de geometria fora da tela.
* **Custo Computacional:** O uso de Path Tracing é mais custoso computacionalmente. E esse custo também aumenta conforme novas luzes são adicionadas.

## 📚 Referências
* **KAJIYA, James T.** *The Rendering Equation*. ACM SIGGRAPH Computer Graphics, v. 20, n. 4, p. 143-150, 1986.
* **PHARR, Matt; JAKOB, Wenzel; HUMPHREYS, Greg.** *Physically Based Rendering: From Theory to Implementation*. 3rd ed. Morgan Kaufmann, 2016.
* **EPIC GAMES.** *Unreal Engine 5 Documentation: Lumen Technical Details*. Disponível em: [https://docs.unrealengine.com](https://docs.unrealengine.com)
* **EPIC GAMES.** *Unreal Engine 5 Documentation: Path Tracer*. Disponível em: [https://docs.unrealengine.com](https://docs.unrealengine.com)