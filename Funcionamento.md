### Fluxograma de Funcionamento

Abaixo é apresentado o Fluxograma de Funcionamento do dispenser de mascara facila. Basicamente o fluxo segue a seguinte estrutura: Início -> Verifica se há mascara no dispenser -> Se não, envia mensagem via protocol MQTT inform para repor - > Se sim -> Verifica se há luz -> Se sim, dispositivo ativo -> se não, libera a máscara e retorna o fluxo -> Fim.

![fluxograma](https://github.com/feimbimbo/dispenser/blob/master/Screen%20Shot%202020-06-29%20at%2019.04.58.png)

Chegamos ao resultado esperado. Com o dispenser abrindo e liberando uma máscara enquanto houvesse conteúdo e, através do protocolo MQTT quando finalizasse enviando um sinal informando a necessidade de reposição.
Afim de demonstrar os resultados esperados, foi gravado um video e realizado o upload na plataforma Youtube.

_**Segue o link de apresentação do video:**_

https://www.youtube.com/watch?v=ffRza8K6Nkw

Abaixo o passo a passo de funcionamento do Dispenser de Máscaras:

![foto1](https://github.com/feimbimbo/dispenser/blob/master/Screen%20Shot%202020-06-29%20at%2019.44.07.png)

![foto2](https://github.com/feimbimbo/dispenser/blob/master/Screen%20Shot%202020-06-29%20at%2019.44.17.png)

![foto3](https://github.com/feimbimbo/dispenser/blob/master/Screen%20Shot%202020-06-29%20at%2019.44.28.png)

![foto4](https://github.com/feimbimbo/dispenser/blob/master/Screen%20Shot%202020-06-29%20at%2019.44.41.png)

![foto5](https://github.com/feimbimbo/dispenser/blob/master/Screen%20Shot%202020-06-29%20at%2019.44.55.png)