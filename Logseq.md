### [Logseq](https://logseq.com/) - ведение повседневных заметок
open-source программа поможет с повседневными заметками и их организацией, построит связный граф. Альтернатива [Obsidian](https://obsidian.md/).

Ссылка на [документацию.](https://docs.logseq.com/#/page/contents)

#### Советы:
- основная идея программы — научиться мыслить о структуре информации как о графе. Представляйте любую информацию, как какое-то утверждение из которого вытекает следующего. Из следующего вытекает еще одно и т.д. по цепочке. 
- [объяснение](https://discuss.logseq.com/t/graphical-explanation-of-pages-blocks-and-references/15966) графовой структуры
* установите несколько полезных расширений: 
<img src="https://github.com/be2rlab/KnowledgeBase/assets/65085868/2b8a84a0-d5c5-4341-ac0b-33692f0064cf" width="350"> 
<img src="https://github.com/be2rlab/KnowledgeBase/assets/65085868/09fcceb2-e2dc-4ee4-8f54-91149fdac361" width="1100"> 

+ Logseq Markmap Plugin построит ментальные карты. Именно они дают представление о структуре информации в виде [ориентированного дерева](https://ru.wikipedia.org/wiki/%D0%94%D0%B5%D1%80%D0%B5%D0%B2%D0%BE_(%D1%82%D0%B5%D0%BE%D1%80%D0%B8%D1%8F_%D0%B3%D1%80%D0%B0%D1%84%D0%BE%D0%B2)). Но построить карту можно только для определенной даты, не для всей старницы. 
<img src="https://github.com/be2rlab/KnowledgeBase/assets/65085868/c4ccd25a-d948-44ce-898d-e49fbd8454f1" width="1100">

+ Logseq Plugin Bullet Threading нарисует связи: 
<img src="https://github.com/be2rlab/KnowledgeBase/assets/65085868/59377246-ab2c-44fe-85c8-25ec2419b895" width="350">

- Можно добавить `pdf` файл и даже `html`(установив плагин `Logseq MHTML/HTML View Plugin`) просто перетащив его в любой модуль. Модуль — единица информации (узел графа), слева от которого стоит кружочек.
- Создавая новый модуль в другом модуле вы создаете новый уровень в иерархии информации.
- Переходить между уровнями можно нажатием: `tab` и `shift+tab`, к нижнему и верхнему узлу графа соответственно.
- Нажатие на кружочек откроет модуль и его подмодули. Справа вверху есть стрелочки,чтобы переходить между уровнями. Такой переход будет возможен только, если вы предварительно создали этот уровень нажатием на кружочек слева от модуля.

#### Недостатки:
- Logseq отображает узлы file и file-path в графе, что может быть неудобно. [**Пока непонятно, как решить**](https://discuss.logseq.com/t/logseq-graph-shows-nodes-for-all-pdf-files-that-have-referenced-highlights-as-well-as-a-file-node-and-file-path-node/16109)
