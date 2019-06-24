# Instalando JDK e JRE

## JDK e JRE Windows

## JAVA Development Kit - JDK:
 
Faça o download da versão mais atual aqui: 
> http://www.oracle.com/technetwork/java/javase/downloads/index.html

Após a conclusão do download execute o instalador e siga as instruções até concluir (**next** > **next** **finish**). É possível definir nesta etapa o diretório de instalação, que será muito importante para configurar o JDK.

Junto ao JDK será instalado o JRE (JAVA Runtime Environment) que permite executar os programas em Java no seu sistema operacional. 

## Configurando JAVA no Windows

Vá para o **painel de controle** > **Sistema e segurança** > **Sistema** > **Configurações avançadas do sistema** > **Váriaveis de ambiente**. Crie ou edite as váriaveis de sistema listadas a seguir: 

## **JAVA_HOME**
Informe o diretório de instalação do JDK.
Exemplo: 

C:\Program Files\Java\jdk1.8.0_45

![](http://www.matera.com/br/wp-content/uploads/2015/05/Figura2.png)
### **Path**
Informe %JAVA_HOME%\bin

![](http://www.matera.com/br/wp-content/uploads/2015/05/Figura3.png)
### **CLASSPATH**
Informe %JAVA_HOME%\lib\tools.jar

![](http://www.matera.com/br/wp-content/uploads/2015/05/Figura4.png)

Para confirmar que a instalação foi um sucesso digite "**java -version**" no prompt de comando.
A resposta deve ser a da figura abaixo. 
![](http://www.matera.com/br/wp-content/uploads/2015/05/Figura5.png)

Após essa etapa podemos começar a configurar o ambiente de desenvolvimento. Clique neste link para instalar e configurar o Eclipse IDE! [Configurar eclipse](https://github.com/ES2-UFPI/Trabalho-Final-Mavericks/wiki/Tutorial-de-Instala%C3%A7%C3%A3o-do-Eclipse-IDE)
