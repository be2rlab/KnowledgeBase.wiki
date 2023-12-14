Differentiable physics - это подход к симуляции, который использует методологию из мира нейронный сетей. На каждом шаге симуляции конечный loss можно продифференцировать.  

Мне сильно помогло понять общую концепцию картинка с баскетболистом. И внимательное ознакомление с механизмом обратным распространением ошибки. 
![изображение](https://github.com/be2rlab/KnowledgeBase/assets/40656018/b8b65137-8bfe-4873-b7a7-3f9ef2add58e)

[DiffCVGP workshop](https://www.youtube.com/watch?v=i2O72iMe9ug) -- Авторы рассказывают про DiffTaichi (differentiable programming framework)  и попутно объясняют базовые концепции. Также есть расширенная версия [воркшопа](https://www.youtube.com/watch?v=4kfnMhPCpYo)  

[DoJo](https://www.youtube.com/watch?v=TRtOESXJxJQ) -- структура похожая, но здесь авторы описали про новый движок. Написан на Julia. Разъясняют почему их движок лучше, попутно рассказывают про фришн кон, софт и хард контакт и градиент контактных взаимодействий. 
![изображение](https://github.com/be2rlab/KnowledgeBase/assets/40656018/e30e7ac7-38d3-464e-83a3-3a6faf58ec3d)

[Towards Computational Design of Shape and Control for Rigid Robots (phd thesis) Jie Xu](https://people.csail.mit.edu/jiex/thesis/phd_thesis.pdf) -- диссертация одно из создателей RoboGrammar. Освящен аспект применения дифференциальных симуляторов в задаче оптимизации формы манипулятора. Также про это есть отдельная [статья](https://arxiv.org/pdf/2107.07501.pdf). Самое интересно как всегда запрятано, в [доп материалах описаны](https://people.csail.mit.edu/jiex/papers/DiffHand/supp.pdf) loss. 

Внимание книга
[Physics-based Deep Learning Book](https://physicsbaseddeeplearning.org/intro.html)


Deep Learning in Scientific Computing -- Курс от мистеров из ETH Zürich про наше любимое. Я сам ещё не ознакомился но выглядит, так что стоит. 


* [ETH Zürich DLSC: Course Introduction](https://www.youtube.com/watch?v=y6wHpRzhhkA&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=1&pp=iAQB)
* [ETH Zürich DLSC: Introduction to Deep Learning Part 1](https://www.youtube.com/watch?v=q8bAXSBRz3k&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=2&pp=iAQB)
* [ETH Zürich DLSC: Introduction to Deep Learning Part 2](https://www.youtube.com/watch?v=GWjnFVIGwIg&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=3&pp=iAQB)
* [ETH Zürich DLSC: Physics-Informed Neural Networks - Introduction](https://www.youtube.com/watch?v=Oh1nhCNlqjg&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=4&pp=iAQB)
* [ETH Zürich DLSC: Physics-Informed Neural Networks - Applications](https://www.youtube.com/watch?v=IDIv92Z6Qvc&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=5&pp=iAQB)
* [ETH Zürich DLSC: Physics-Informed Neural Networks - Limitations and Extensions](https://www.youtube.com/watch?v=FAfVbrufiZM&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=6&pp=iAQB)
* [ETH Zürich DLSC: Introduction to Operator Learning Part 1](https://www.youtube.com/watch?v=MUYpmqXtJWs&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=7&pp=iAQB)
* [ETH Zürich DLSC: Introduction to Operator Learning Part 2](https://www.youtube.com/watch?v=kGACWUjHHMY&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=8&pp=iAQB)
* [ETH Zürich DLSC: Deep Operator Networks](https://www.youtube.com/watch?v=f0nh-4EaJFI&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=9&pp=iAQB)
* [ETH Zürich DLSC: Neural Operators](https://www.youtube.com/watch?v=QaCfIZl9XEo&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=10&pp=iAQB)
* [ETH Zürich DLSC: Fourier Neural Operators and Convolutional Neural Operators](https://www.youtube.com/watch?v=K-ZAKqzptTE&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=11&pp=iAQB)
* [ETH Zürich DLSC: Introduction to Differentiable Physics Part 1](https://www.youtube.com/watch?v=1Edfts3UzaY&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=12&pp=iAQB)
* [ETH Zürich DLSC: Introduction to Differentiable Physics Part 2](https://www.youtube.com/watch?v=iQ96Bil0rjE&list=PLJkYEExhe7rYY5HjpIJbgo-tDZ3bIAqAm&index=13&pp=iAQB)


[DLSC-github](https://github.com/mroberto166/CAMLab-DLSCTutorials)

[DLSC-github2](https://github.com/benmoseley/DLSC-2023)

[Примеры использования Brax](https://github.com/DesmondZhong/diff_sim_grads)

## Пулл статей
[ссылка на кролика](https://www.researchrabbitapp.com/collection/public/PLO5R95MZG)
 