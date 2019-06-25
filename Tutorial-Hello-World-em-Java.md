Este tutorial tem como objetivo explicar o básico da linguagem de programação orientada a objetos Java, utilizando como exemplo o clássico "Hello World!", muito utilizado para apresentar uma nova linguagem a alguém que ainda não a conheça.

## Pré-requisito
* [Tutorial de Instalação do JAVA JDK JRE](https://github.com/ES2-UFPI/Trabalho-Final-Mavericks/wiki/Tutorial-de-Instala%C3%A7%C3%A3o-do-JAVA-JDK-JRE)
* [Tutorial de Instalação do Eclipse IDE](https://github.com/ES2-UFPI/Trabalho-Final-Mavericks/wiki/Tutorial-de-Instala%C3%A7%C3%A3o-do-Eclipse-IDE)
* [Tutorial Hello World em Java](https://github.com/ES2-UFPI/Trabalho-Final-Mavericks/wiki/Tutorial-Hello-World-em-Java)

## Classes em Java
Cada classe de um arquivo Java é considerada um objeto, que pode conter atributos e métodos que ditam como se dará o funcionamento de uma aplicação. Para este tutorial será criado um arquivo/classe "Main.java".

```Java
public class Main 
{
    public static void main(String[] args) 
    {
        System.out.println("Hello World!");
    }
}
```

Toda linha de código deve ser escrito dentro de uma classe para que possa ser executada pelo programa. A classe apresentada acima é a classe Main, que está declarada(encapsulada) como `public`, que significa que ela pode ser acessada por outras classes.

```Java
public static void main(String[] args)
```

Dentro dela há o método main, que também é público, mas dessa vez está marcado como `static`, isso significa que esse método não precisa ser instanciado para funcionar. `void` significa que o método não retorna nenhum valor.

```Java
System.out.println("Hello World!");
```

O argumento dentro do método é uma chamada de outro método, o `println`, pertencente a uma classe pré-define de Java chamada `System`. Dentro dos parênteses está seu parâmetro, que se trata do texto que será impresso no console após o programa executar. 

Caso você tenha executado este código pelo Eclipse IDE, você deverá ver o seguinte resultado no console:
![](https://i.imgur.com/unMn1wp.png)

## Links Externos

Toda a documentação de Java pode ser encontrada no site da Oracle: 
> https://docs.oracle.com/javase/8/docs/