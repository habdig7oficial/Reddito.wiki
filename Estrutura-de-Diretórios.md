# Estrutura de Diretórios 

O Reddito utiliza-se de vários arquivos com diversas extensões para funcionar corretamente por isso se torna vital manter uma estrutura de diretórios simples, organizada e bem documentada. Por isso atualmente utilizamos a seguinte estrutura:


```
.
├── index.html
├── LICENSE
├── README.md
└── src
    ├── assets
    │   ├── CSS
    │   │   └── style.css
    │   ├── Docs
    │   │   └── briefing.pdf
    │   ├── Images
    │   └── JS
    │       └── script.js
    └── HTML
        ├── components
        │   └── component.html
        └── other.html

```
## Arquivos Importantes:

**Em especial há alguns arquivos importantes de forma prática e/ou descritiva, que serão listadas abaixo:**

| Arquivos | Função |
|--- |--- 
| index.html | Inicia o processo de deploy (sem backend) pelo github. | 
| LICENSE | Descreve as condições (Licença) em que o projeto é distribuído |
| README.md | Descreve algumas informações básicas do projeto |
| .gitignore | Define os arquivos que **NÃO** serão subidos para o github |
| .prettierrc.toml | Define o nosso estilo de código para maior organização |


## Pastas e suas funções:

**Dividimos nossos arquivos entre as pastas baseando-se na:**

* Função dos Arquivos
* Extensão

confira a função de cada pasta: 


| Pasta | Função |
|--- |--- 
| ./ | Raíz do projeto possui os arquivos mais importantes | 
| src/ | Todos os arquivos relacionados a parte funcional do projeto |
| assets/ | Arquivos que serão servidos ao cliente |
| **CSS/** | Todos os arquivos .css (folhas de estilo) |
| **Docs** | Outros documentos e assets como (.pdf .docx .odt) |
| **Images** | Todas as imagens utilizadas no cliente (.svg, .png, .jpg ...)|
| **JS** | Todos os arquivos .js (ECMAScript) utilizados no lado cliente|
| HTML/ | Todas os arquivos .html (páginas que serão servidas) |



-------------------------------

### Este documento é parte da documentação do Reddito
**Copyright (c) 2022 Anne dos Santos Ribeiro, Carolina Barbosa Pacífico de Almeida, Heloísa Real, Julie Missae Sanday, Maria Clara Gomes Gonçalves, Mateus Felipe da Silveira Vieira**

[![GFDL logo ](https://www.gnu.org/graphics/gfdl-logo.svg)](https://www.gnu.org/licenses/fdl-1.3.html)

Permissão concedida para copiar, distribuir e/ou modificar este documento sob os termos da Licença de Documentação Livre GNU, Versão 1.3 ou qualquer versão mais recente publicada pela Free Software Foundation; sem Seções Invariantes, Textos de Capa Frontal, e sem Textos de Contracapa. Uma cópia da licença está incluída na seção intitulada [“GNU Free Documentation License”](https://github.com/habdig7oficial/Reddito/wiki/GNU-Free-Documentation-License) ou no site oficial do GNU [(https://www.gnu.org/licenses/fdl-1.3.pt-br.html)](https://www.gnu.org/licenses/fdl-1.3.pt-br.html)

