O ambiente de desenvolvimento básico para criar questões para esse projeto são:

* [R](https://cran.r-project.org/)
* [RStudio](https://www.rstudio.com/)
* [shinyExams](https://github.com/flaviobarros/shinyExams)
* [tidyverse](https://www.tidyverse.org/)

O R é a linguagem de programação utilizada para criar as questões; o RStudio é a IDE; o shinyExams é um addin criado para facilitar a criação de questões com templates; o tidyverse instala diversos pacotes necessários.

## Instalação

Para instalação do R + RStudio você pode seguir as instruções nos respectivos sites, baixando os binários de acordo com o seu sistema operacional. Com relação aos demais pacotes;

```
install.packages("tidyverse", dependencies=TRUE)
devtools::install_github("flaviobarros/shinyExams", dependencies=TRUE)
```