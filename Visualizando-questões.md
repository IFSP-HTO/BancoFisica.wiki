Durante a fase de desenvolvimento de novas questões é comum precisar visualizar as questões de tempos em tempos. Assim este projeto conta com duas formas de visualizar questões prontas: em PDF e em HTML.

## PDF

Na pasta R você encontra dois arquivos: CRIAR-PDF.R e CRIAR-HTML.R. Há seções de código para compilar todas as questões de uma certa pasta. Por exemplo:

```R
############### calorimetria ##################
## Definindo a pasta com as questoes do exame
assunto = "calorimetria"
myexam <- dir(paste0("./BancoDeQuestoes/",assunto), pattern = ".rnw", ignore.case=TRUE)
## Gerando HTML com o arquivo da questao
set.seed(12018)
exams2pdf(myexam, n = 1,
          name=assunto,
          encoding = "UTF-8",
          edir = paste0("./BancoDeQuestoes/",assunto),
          template = "plain8")
```
nesse caso você consegue visualizar todas as questões em PDF de calorimetria. Assim que este código for rodado se abrirá uma janela no RStudio com as questões em PDF.

## HTML

Por vezes uma questão renderiza bem em PDF mas não em HTML. Por isso é necessário verificar se está tudo ok com o HTML. Outro exemplo:

```R
############### aceleracao media ##################
## Definindo a pasta com as questoes do exame
myexam <- dir("./BancoDeQuestoes/acel/", pattern = ".rnw", ignore.case=TRUE)

## Gerando HTML com o arquivo da questao
set.seed(12018)
exams2html(myexam, n = 1,solution=TRUE,
           encoding = "UTF-8",
           edir = "./BancoDeQuestoes/acel",
           template = "plain8")
```