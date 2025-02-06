## Desafio: Comparação de números de tipos primitivos -> Complemento de Dois
### Tecnologia: Java 
### Descrição

> Medium - Comparação de números de tipos primitivos -> Complemento de Dois.
>
> A partir dos desafios contidos aqui no Tip 1, foi possível escrever o artigo no Medium [Validação de Sequência de Parênteses](https://medium.com/@henriqueotogami/validação-de-sequência-de-parênteses-e969e5560480), compartilhando a minha estratégia para realizar a implementação.

<br>

<div align="center">
<img width="auto" src="https://github.com/henriqueotogami/gist-otogami-tips/blob/main/src/main/resources/com/otogamidev/gist/images/Medium-TwosComplement-Image-01.png?raw=true">
</div>

<br>

### Código

### [TwosComplement.java](https://gist.github.com/henriqueotogami/ec1fc3e2a5b1349b22ae6eb02a198551)

``` java
public class TwosComplement {
  
    final static int BINARY_INDICATOR = 2;
    final static int BYTE_SIZE = 8;
    final static int MINUS_ONE = ((int) -1);
  
    public static int calculate(final int decimal) {
      
//        secondComplement = [(2 ^ n) - |decimalToParser|]
      
        int decimalToParser = decimal;
        final boolean isNegativeDecimal = (0 > decimalToParse);
        if(isNegativeDecimal) {
            decimalToParser = Math.multiplyExact(decimalToParser, MINUS_ONE);
        }
      
        int secondComplement = (((int) Math.pow(BINARY_INDICATOR, BYTE_SIZE)) - decimalToParser);
        secondComplement = Math.multiplyExact(secondComplement, MINUS_ONE);
        return secondComplement;
    }
}

```

<br>
<hr>

### [JavaTwosComplement.java](https://gist.github.com/henriqueotogami/8befc39d52d4ded25a85c131f27dc161#file-javatwoscomplement-java)

```` java

public class TwosComplementOnJava {
  
    static int calculate(final int decimalToParser) {
      
        final int BYTE_MIN_VALUE = -127;
        final int BYTE_MAX_VALUE = 127;
        int integerFirstComplement = 0;

        if((BYTE_MIN_VALUE > decimalToParser) || (decimalToParser > BYTE_MAX_VALUE)) {
            integerFirstComplement = TwosComplement.calculate(decimalToParser);
        } else {
            integerFirstComplement = decimalToParser;
        }
        return integerFirstComplement;
    }
}

````
