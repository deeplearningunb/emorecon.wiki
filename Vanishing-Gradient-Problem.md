Gradientes de redes neurais são obtidas usando "backpropagation" (retropropagação). Resumidamente, a retropropagação encontra as derivadas da rede movendo camada por camada, começando da final até a inicial. Nessa cadeia, as derivadas de cada camada são multiplicadas na rede computando do fim ao início. Um pequeno gradiente significa que os pesos e tendências das camadas iniciais não serão atualizadas devidamente com cada sessão de treinamento. Visto que essas camadas iniciais são geralmente cruciais para reconhecer os elementos dos dados de input, esse problema pode levar a uma falta de acurácia que comprometa toda a rede.
A solução mais simples é usar outras funções de ativação que não causem derivadas pequenas. 
Além disso, as redes residuais também podem ser usadas. Essas redes ligam os valores iniciais aos resultados passados pela função, não comprometendo nem desprezando valores importantes das derivadas.

![](https://cdn-images-1.medium.com/max/1600/1*mxJ5gBvZnYPVo0ISZE5XkA.png)

Batch normalization (normalização de grupos) também pode resolver o problema. Visto que o problema se dá por conta de grandes inputs mapeados em pequenos, causando o desaparecimento das derivadas, essa normalização |x| reduz o problema pois x não alcança valores fora da função Sigmoid.

![](https://cdn-images-1.medium.com/max/1600/1*XCtAytGsbhRQnu-x7Ynr0Q.png)

> outros links:
https://www.quora.com/What-is-the-vanishing-gradient-problem
https://en.wikipedia.org/wiki/Vanishing_gradient_problem
https://towardsdatascience.com/intuit-and-implement-batch-normalization-c05480333c5b